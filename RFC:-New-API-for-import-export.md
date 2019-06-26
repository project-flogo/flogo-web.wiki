## Summary

Introduces a new process for importing/exporting that addresses existing limitations.

## Motivation

The current import process only allows to tap into the processing of a single handler or a single resource at a time. This approach limits the flexibility of the import and makes it complicated to incorporate processing actions defined at the root app.json level and to process handlers that are linked to more than on action (`triggers[].handler.actions[]` array). It also makes it complicated to incorporate concepts that span beyond the scope of a single handler or resource, such as channels and subflows, because there's no access to the rest of the application being imported.

### Support for shared actions

```
                        +----------------------------+
                        |         1. action          |
                        |                            v
+---------+         +---+-----+                 +----+-----+
| trigger +-------->+ handler +---------------->+ resource |
+---------+         +---+-----+   2. actions[]  +----------+
                        |
                        | 3. actionId
                        v
                    +---+----+
                    | action |
                    +--------+

```

```
+---------+       +----------+      +--------+         +----------+
| trigger |------>| handler |------>| action |-------->| resource |
+---------+       +---+-----+       +--------+         +----------+
```

## Basic example

The plugin exposes a single function that when called will import all its related objects (handlers, actions, resources).

The general idea is that we provide both the raw app and an application "draft", the application draft represents the  work in progress. If the plugin wants to import something it needs to register it into the app draft. Whatever changes made to the app draft are the changes that are going to be persisted.

```ts
/** 
Function exposed by the plugin. This function will be called during the import process.
@param {RawAppWrapper} rawAppWrapper - original app being imported plus some utility functions to make it easier to query the app 
@param {AppDraft} appDraft - the in progress work
*/
export function flowImporter(rawAppWrapper: RawAppWrapper, appDraft: AppDraft) {
  // use utility to query for handlers 
  const originalHandlers = rawAppWrapper.getHandlersByType('github.com/project-flogo/flow');
 
  originalHandlers.forEach(
    originalHandler => {
      const normalizedHandler = runSomeFlowSpecificLogic(originalHandler);
      // plugin knows how to navigate its type of handler
      const flowId = origHandler.action.flowId;
      let resource = appDraft.resources.get(flowId);
      if (!resource) {
         const rawResource = rawAppWrapper.resources.get(flowId);
         resource = normalizeFlow(resource);
      }
      const trigger = appDraft.triggers.get(origHandler.triggerId);
      // resource is a direct reference, this way we can remove the burden from resource plugin of reconciling the
      // resources/triggers/handlers with the normalized ids.
      trigger.addHandler({
        ...origHandler,
        resource,
      });
    }
  );

}

```

## Detailed design

### Exposed to the plugin

#### RawAppWrapper

`RawAppWrapper` provides access to the app being imported and expands it with utilities to make it easier to navigate said app.

```ts
interface RawAppWrapper {
  rawApp: FlogoCore.App;
  getResourcesByRef(ref: string): FlogoCore.Resource[];
  getHandlersByRef(ref: string): FlogoCore.Handler[];
  getResourceById(id: string): FlogoCore.Resource;
}
```

#### App Drafts

App in progress of being imported. Plugin will update the draft with its changes and the draft will be processed and persisted as the actual UI app being saved.

```ts
interface AppDraft {
  name: string;
  // ... other properties like description
  triggers: Map<string, TriggerDraft>;
  resources: Map<string, ResourceDraft>;
}

interface TriggerDraft {
  id: string;
  ref: string;
  getHandlers(): HandlerDraft[];
  addHandler(handler: HandlerDraft);
}

interface HandlerDraft {
  // direct access to its parent
  trigger: TriggerDraft;
  // expect object references and not ids, this way we can normalize the ids afterwards
  // and processing should feel more natural
  resource: ResourceDraft;
}

interface ResourceDraft {
  id: string;
  ref: string;
  name: string;
  data: unknown;
}

```

#### Interface that the plugin needs to implement

```ts
type ImporterFn = (rawAppWrapper: RawAppWrapper, appDraft: AppDraft) => void;
```

### Internal implementation

```ts
function importApp(rawApp: object, plugins: ImporterFn[]) {
  // minimum normalization. no ids normalization
  let appWrapper: RawAppWrapper = createAppWrapper(rawApp);
  let appDraft: AppDraft = createAppDraft(appWrapper);
  plugins.forEach(plugin => plugin(appWrapper, appDraft));
  const importedApp = finalizeDraft(appDraft);
  appService.save(importedApp);
}
```

## Drawbacks

todo

## Alternatives

todo

## Unresolved questions

- how do we handle validation? Maybe we can establish a pre-import/validation phase
- we can also have a post-import phase to allow stuff like reconciling the subflow references which is unavoidable given the UI normalization of ids

## Future possibilities