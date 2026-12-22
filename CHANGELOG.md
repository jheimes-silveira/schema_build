## 0.1.2 - 2025-12-22

* **Descontinuado:** o pacote foi substituído por [`schema_sdui`](https://pub.dev/packages/schema_sdui). `schema_build` não receberá mais manutenção; migre imports e dependência para `schema_sdui`.
* **Docs:** README atualizado com aviso de depreciação e instruções de migração.

## 0.1.1

* **Component Properties**: Added `properties` field to `ComponentDefinition` to allow default values for new nodes.
* **Node Initialization**: `WidgetNode` now automatically inherits default properties from its `ComponentDefinition`.

## 0.1.0

* Initial release of `schema_build`.
* **Server-Driven UI (SDUI)** engine with JSON schema support.
* **Visual Builder**: Drag-and-drop editor for layout creation.
* **Reactive Architecture**: Push-based state management via `SchemaComponentController`.
* **Extensible System**: Easy registration of custom components.
* **Zero-Rebuild Reactivity**: Logic observation via `updateExternalState`.
* **Async Lifecycle**: `onInit` hook for component setup.
