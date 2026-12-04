# Les 12 fichiers du cas d'usage `createClass`

Copie figée de `backend/lms/application/classes/createClass/`, dépôt privé `tpb-lms`, commit `99deac6` (2026-12-02).
Chaque section ci-dessous est un fichier du dossier, avec son nom exact et son contenu exact.

## `createClassController.ts`

```ts
import type { AuthoringContext } from '../../../types/AuthoringContext.types.js';
import { createClassHandle } from './createClassHandle.js';
import { toErrorStatus } from '../../_shared/httpStatus.js';

export const createClassController = async (request: Request, ctx: AuthoringContext, param?: string): Promise<Response> => {
  try {
    const result = await createClassHandle(request, ctx, param);
    if (!result.ok) return Response.json({ error: result.error }, { status: toErrorStatus(result.error) });
    return Response.json(result.value, { status: 201 });
  } catch (error) {
    return Response.json({ error: (error as Error).message }, { status: 500 });
  }
};
```

## `createClassHandle.ts`

```ts
import { fail, type Result } from '../../../domain/core/Result.js';
import type { AuthoringContext } from '../../../types/AuthoringContext.types.js';
import { createClassValidateInput } from './createClassValidateInput.js';
import { createClassHydrateContext } from './createClassHydrateContext.js';
import { createClassValidateContext } from './createClassValidateContext.js';
import { createClassCheckPolicies } from './createClassCheckPolicies.js';
import { createClassExecute } from './createClassExecute.js';
import { createClassFilter, type ClassView } from './createClassFilter.js';
import { createClassTrack } from './createClassTrack.js';

export const createClassHandle = async (request: Request, ctx: AuthoringContext, _param?: string): Promise<Result<string, ClassView>> => {
  const input = await createClassValidateInput(request);
  if (!input.ok) return fail(input.error);
  const context = await createClassHydrateContext(input.value, ctx);
  if (!context.ok) return fail(context.error);
  const validated = createClassValidateContext(context.value);
  if (!validated.ok) return fail(validated.error);
  const policy = createClassCheckPolicies(ctx);
  if (!policy.ok) return fail(policy.error);
  const executed = await createClassExecute(context.value, ctx);
  if (!executed.ok) return fail(executed.error);
  const view = createClassFilter(executed.value);
  createClassTrack(ctx.actor, view.id);
  return { ok: true, value: view };
};
```

## `createClassValidateInput.ts`

```ts
import { z } from 'zod';
import { MediaItemSchema } from '../../../domain/MediaItem.js';
import { fail, succeed, type Result } from '../../../domain/core/Result.js';
import { NODE_KINDS } from '../../../domain/NodeKind.js';

const Schema = z.object({
  id: z.string().min(1).optional(),
  courseId: z.string().min(1, 'courseId is required'),
  parentClassId: z.string().min(1).nullable().optional(),
  nodeKind: z.enum(NODE_KINDS).default('LESSON'),
  name: z.string().min(1, 'name is required'),
  description: z.string().optional(),
  mediaJson: z.array(MediaItemSchema).optional(),
  sysOrderIndex: z.number().int().optional(),
  contentMd: z.string().optional(),
  transcriptMd: z.string().optional(),
  // Copyable resource/prompt panels (e.g. mined toolkit: Google Docs, harvested GPT prompts).
  // Stored in raw_json.tpb_resources_json — rendered as collapsed copy-first panels, NOT inline
  // in the lesson body. Mirrors transcriptMd (zero-migration).
  resourcesJson: z.array(z.object({ title: z.string(), content: z.string() })).optional(),
  stepType: z.string().optional(),
  rawJson: z.record(z.string(), z.unknown()).optional(),
});
export type CreateClassInput = z.infer<typeof Schema>;

export const createClassValidateInput = async (request: Request): Promise<Result<string, CreateClassInput>> => {
  let body: unknown;
  try { body = await request.json(); } catch { return fail('invalid JSON body'); }
  const parsed = Schema.safeParse(body);
  if (!parsed.success) return fail(parsed.error.issues.map((i) => i.message).join('; '));
  return succeed(parsed.data);
};
```

## `createClassHydrateContext.ts`

```ts
import { fail, succeed, type Result } from '../../../domain/core/Result.js';
import type { AuthoringContext } from '../../../types/AuthoringContext.types.js';
import type { ClassRow } from '../../../domain/repositories/LmsClassRepository.js';
import type { CreateClassInput } from './createClassValidateInput.js';

import type { CreateClassContext } from './createClassHydrateContext.types';
export type { CreateClassContext };



export const createClassHydrateContext = async (input: CreateClassInput, ctx: AuthoringContext): Promise<Result<'NOT_FOUND', CreateClassContext>> => {
  const course = await ctx.courseRepo.findById(input.courseId);
  if (!course) return fail('NOT_FOUND' as const);
  let parent: ClassRow | null = null;
  if (input.parentClassId) {
    parent = await ctx.classRepo.findById(input.parentClassId);
    if (!parent) return fail('NOT_FOUND' as const);
  }
  return succeed({ input, course, parent });
};
```

## `createClassHydrateContext.types.ts`

```ts
import type { CourseRow } from '../../../domain/repositories/LmsCourseRepository.js';
import type { ClassRow } from '../../../domain/repositories/LmsClassRepository.js';
import type { CreateClassInput } from './createClassValidateInput.js';

export interface CreateClassContext { input: CreateClassInput; course: CourseRow; parent: ClassRow | null; }
```

## `createClassValidateContext.ts`

```ts
import { fail, succeed, type Result } from '../../../domain/core/Result.js';
import type { CreateClassContext } from './createClassHydrateContext.js';

// Tree invariants (actor-independent):
//  - SECTION nodes are pure folders: they must NOT carry media.
//  - A parent must be a SECTION in the SAME course (no LESSON-parent, no cross-course).
export const createClassValidateContext = (context: CreateClassContext): Result<string, void> => {
  const { input, parent } = context;
  const hasMedia = Array.isArray(input.mediaJson) && input.mediaJson.length > 0;
  if (input.nodeKind === 'SECTION' && hasMedia) return fail('SECTION_CANNOT_HAVE_MEDIA');
  if (parent) {
    if (parent.node_kind !== 'SECTION') return fail('PARENT_MUST_BE_SECTION');
    if (parent.course_id !== input.courseId) return fail('PARENT_COURSE_MISMATCH');
  }
  return succeed(undefined);
};
```

## `createClassCheckPolicies.ts`

```ts
import { hasScope } from '@the-play-button/tpb-sdk-js';
import { fail, succeed, type Result } from '../../../domain/core/Result.js';
import type { AuthoringContext } from '../../../types/AuthoringContext.types.js';

const REQUIRED_SCOPE = 'lms:class:write';

export const createClassCheckPolicies = (ctx: AuthoringContext): Result<'FORBIDDEN', 'allowed'> =>
  hasScope(ctx.actor.scopes, REQUIRED_SCOPE) ? succeed('allowed' as const) : fail('FORBIDDEN' as const);
```

## `createClassExecute.ts`

```ts
import { succeed, type Result } from '../../../domain/core/Result.js';
import type { AuthoringContext } from '../../../types/AuthoringContext.types.js';
import type { ClassRow } from '../../../domain/repositories/LmsClassRepository.js';
import type { CreateClassContext } from './createClassHydrateContext.js';

export const createClassExecute = async (context: CreateClassContext, ctx: AuthoringContext): Promise<Result<string, ClassRow>> => {
  const { input } = context;
  const id = input.id ?? `class_${crypto.randomUUID()}`;
  // Inline step content + step type live in raw_json.tpb_content_md /
  // tpb_step_type — that is the SSOT the viewer reads (CoursesService.enrichClass
  // maps raw.tpb_content_md / raw.tpb_step_type). The content_md /
  // step_type columns are never read, so we do NOT write them (§ ALWAYS FAIL
  // HARD — no dead write path). The creator stamp is always last so it cannot be
  // overwritten (§ actor stamping).
  const rawJson = {
    ...(input.rawJson ?? {}),
    ...(input.stepType ? { tpb_step_type: input.stepType } : {}),
    ...(input.contentMd ? { tpb_content_md: input.contentMd } : {}),
    ...(input.transcriptMd ? { tpb_transcript_md: input.transcriptMd } : {}),
    ...(input.resourcesJson?.length ? { tpb_resources_json: input.resourcesJson } : {}),
    tpb_created_by: ctx.actor.email ?? ctx.actor.id,
  };
  const row = await ctx.classRepo.insert({
    id, courseId: input.courseId, parentClassId: input.parentClassId ?? null,
    nodeKind: input.nodeKind, name: input.name, description: input.description ?? null,
    mediaJson: input.mediaJson, sysOrderIndex: input.sysOrderIndex,
    rawJson,
  });
  return succeed(row);
};
```

## `createClassFilter.ts`

```ts
import type { ClassRow } from '../../../domain/repositories/LmsClassRepository.js';

import type { ClassView } from './createClassFilter.types';
export type { ClassView };



export const createClassFilter = (row: ClassRow): ClassView => ({
  id: row.id, course_id: row.course_id, parent_class_id: row.parent_class_id,
  node_kind: row.node_kind, name: row.name, description: row.description,
  media: row.media_json ? JSON.parse(row.media_json) : [], order_index: row.sys_order_index,
});
```

## `createClassFilter.types.ts`

```ts

export interface ClassView {
  id: string; course_id: string; parent_class_id: string | null;
  node_kind: string; name: string; description: string | null;
  media: unknown; order_index: number;
}
```

## `createClassTrack.ts`

```ts
import { log } from '@the-play-button/tpb-sdk-js/logger';
import type { LmsActor } from '../../../types/HandlerContext.types.js';

export const createClassTrack = (actor: LmsActor, id: string): void => {
  log.info('[lms] class created', { id, actor: actor.bastionUserId ?? actor.type });
};
```

## `index.ts`

```ts
export { createClassController } from './createClassController.js';
```
