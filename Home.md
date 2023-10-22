`Doctorenv` is a checklist tool that helps developers to check if they have everything to contribute in a project.

In the end the goal is `Save time`, nothing more! 🚀


## Configuration File:

There are 2 ways to create your config that should be called `doctorenv.config.js`:
- Returning an array
- Returning a function

> Check the `examples` in the root folder

### Returning an array
```js
// doctorenv.config.js
module.exports = [
    {
      title: 'NPM',
      task: async ({ bash }) => {
        await bash`npm --version`
      },
    }
]
```

### Returning a function

This function is to facilitate the usage of the builder or other context parameters. Obviusly, you can return a function that returns an array:

```js
// doctorenv.config.js
module.exports = () => [
    {
      title: 'NPM',
      task: async ({ bash }) => {
        await bash`npm --version`
      },
    }
]
```

But the recommended way would be:

```js
// doctorenv.config.js
module.exports = ({ builder }) => {
  return builder
    .task('check package manager')
    .subTask('has npm', ({ bash }) => bash`npm --version`)
    .subTask('has yarn', ({ bash }) => bash`yarn --version`)
    .build()
}
```

## Task:

A task if nothing more than a function that can fails or not. Fail means throw an error.

```js
// doctorenv.config.js
module.exports = ({ builder }) => {
  return builder
    .task('will fail', () => {
      throw Error('any error')
    })
    .task('wont fail', () => {
      console.log('hello world!')
    })
    .build()
}
```

The advantage of being a function is that we can inject some context properties to make your life a little bit easier during the creation of the tasks.


```js
// doctorenv.config.js
module.exports = ({ builder }) => {
  return builder
    .task('with context', (context) => {
      context.bash`cat my_file` // execute a bash command
      context.checkEnv('NODE_ENV') // check if the ENV exists
      context.delay(2000) // wait for 2 seconds
    })
    .build()
}
```