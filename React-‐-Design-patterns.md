
### HOC Pattern
A higher-order component is a function that takes a component as an argument and returns a new component.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/eabde586-7a47-4820-bb4b-c78bd74d665d)


### Container/Presentational Pattern
In react, one way to enforce separation of concerns is by using the container/presentation pattern. with this pattern, we can separate the view from the application logic.
- Presentation components:  that care about how data is shown to the user
- Container components: Components that care about what data is shown in the user
![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/3826a3e9-f7b5-476c-be51-b8a8ca8e5ea1)

### Provider Pattern
In some cases, we want to make available data to many(if not all) components in an application. Although we can pass data to components using props, this can be difficult to do if almost all components in your app nee access tp hte value of the props


![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/e8230a6d-c267-4c18-a6ee-71cc6ebe1c97)


### Compound Pattern
It's a pattern in React, where several components are used together such that they share an implicit state that allows them to communicate with each other in the background. This pattern is used when multiple components work together to have a shared state and handle logic together. An example of compound of components can be seen in HTML with the select and options elements. They don't do much on their own, but together they allow you to create a complete experience. When you click on an option, select knows which option you clicked. Like select and option, the components share the state on their own, so you don't have to explicitly configure them.

Compound components provide a more flexible way to share state within React applications, which makes it easier to maintain and debug your apps

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/cb189b4b-9f7c-40af-81eb-b16eac0a089e)


