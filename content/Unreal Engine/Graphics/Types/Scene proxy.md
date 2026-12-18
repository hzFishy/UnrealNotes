
All primitive types which are rendered must create an `FPrimitiveSceneProxy`, this is done inside `UPrimitiveComponent::CreateSceneProxy`.


`FPrimitiveSceneProxy::GetViewRelevance` is an important function, it decides if a proxy should be rendered, and what "kind" of rendering method it should use.

For example the properties `bStaticRelevance` and `bDynamicRelevance` will impact if `FPrimitiveSceneProxy::DrawStaticElements` or `FPrimitiveSceneProxy::GetDynamicMeshElements` is called.

Note: `DrawStaticElements` is called once in `FPrimitiveSceneInfo::AddStaticMeshes` which is called by `FScene::Update`. On scene init, or when the mesh is dirtied.

It uses `FStaticMeshBatchRelevance` with `FStaticPrimitiveDrawInterface` -> `FBatchingSPDI`, see `DrawMesh` function.
