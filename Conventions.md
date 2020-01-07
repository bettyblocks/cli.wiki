## Component types

To ensure interoperability between complementary component sets we defined a component type convention. This regards building a custom set on top of the __default component set__, or creating distinct sets with different goals or focus that need to be used together.

The __default component set__ supports the following standardized types:

* `BODY_COMPONENT`;
* `LAYOUT_COMPONENT`;
* `CONTAINER_COMPONENT`;
* `FORM_COMPONENT`;
* `CONTENT_COMPONENT`.

### Body Component

The `BODY_COMPONENT` type is added to the `allowedTypes` field of the __root__ component on every page. This type can be added to every component that needs to be placed on the body of the page directly. For example: __row__, __header__, __footer__ and __navigation__ components could be of this type. In the __default component set__ the `BODY_COMPONENT` type is also added to the `allowedTypes` field of the __column__ and __panel__ components, so body components can also be used there.

### Layout Component

The `LAYOUT_COMPONENT` type is added to components that are part of a layout, for example the __column__ components in a __row__. Therefore this type is added to the `allowedTypes` field of the __row__ in the __default component set__. In a library like Grommet, the __box__ component would be a good example of a layout component, because it can reside in a __grid__, __stack__ or another __box__ component.

### Container Component

The `CONTAINER_COMPONENT` type is added to components that can contain other components, specifically the `BODY_COMPONENT`, `CONTENT_COMPONENT` and other components of the type `CONTAINER_COMPONENT`. In the __default component set__ the `CONTAINER_COMPONENT` type is added to the `allowedTypes` field of the __column__, __form__, __page content__, __data container__ and __data list__ components.

### Form Component

The `FORM_COMPONENT` type can be added to all components that reside in a __form__, like the __checkbox__, __dropdown__ and __submit__ components. This type is added to the `allowedTypes` field of the __form__ component in the __default component set__.

### Content Component

Components of type `CONTENT_COMPONENT` are regular components that make up the content of the page, like __title__, __text__, __image__ and __button__. Content components should not be able to contain other components. This type is added to the `allowedTypes` field of the __column__, __form__, __page content__, __data container__ and __data list__ components in the __default component set__.

*__NOTE:__ This convention will only apply to newly created pages, existing pages will only adhere to the original rules.*
