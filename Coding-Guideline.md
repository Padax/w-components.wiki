1. All w-components should extend WComponent class.
1. Implement life cycle hooks:
    - init: first render for shadow DOMs.
    - update: re-render on attribute change event triggered.
      - Use oldValue/newValue only. Don't use class field directly.
    - render: common rendering logic for init, update, and slot change.
1. Add part attribute for all shadow DOMs for CSS customization from outside.
1. Avoid changing slotted elements (user-defined light DOM.)
    - Exception: w-defined properties of w-components.
1. Create new Event object on custom events dispatched, and the original event should be passed as an EventInit object as the 2nd parameter of Event constructor.
1. Simplify structure layers to single-layered if there is only one child element to make css styles overridden easier (for example, Heading.)