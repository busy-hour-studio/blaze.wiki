<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#purpose">Why Blaze Has Its Own Project Structure?</a>
- <a href="#problem">What Does Problem Blaze Project Structure Solve?</a>
- <a href="#how">How Does Blaze Project Structure Accomplish Its Goal?</a>

<h2 id="purpose">Why Blaze Has Its Own Project Structure?</a>

In a small size project that has a potential to grow to a medium or even a large-scale project, the dependencies between each service will increase as the requirements of the project grows. What usually happen in small size projects is that we usually put some of the service code into a separate file but in a same folder/category (e.g. `middlewares`). As the project grows, maintaining the whole code base will becoming more demanding since everything is located into the directory and when we need to do some refactoring there might be a chance, we will break the rest since we forgot to update the path, etc. To solve these issues, Blaze introduces its own project structure to make the code readable and easily maintainable.

<h2 id="problem">What Does Problem Blaze Structure Solve?</h2>

For example, if you had the following project structures:

```bash
├── src
│ ├── config # any configurations files for the app
│ ├── middlewares # any middlewares files for the app
│ ├── models # any models files for the app
│ ├── migrations # any migrations files for the app
│ ├── repository # any repository files for the app
│ ├── routes # any routes definitions files for the app
│ ├── seeders # any seeders files for the app
│ ├── type # any custom type definitions if needed
│ ├── utils # any utility files for the app
```

If the `middlewares` contains +10 files that is being used in the `router` inside the `routes` folder and for some reason there is a big refactor/changes in the whole code base, we also need to update the whole `router` inside the `routes` folder to apply the changes. There is a chance that we might miss to update one of the `router` and the whole become unusable. Therefore, Blaze introduces its own project structure so we can differentiate which service does the code belongs to.

<h2 id="how">How Does Blaze Accomplish Its Goal?</h2>

To fix the issues that previously mentioned, Blaze introduces its own project structure to make it easier to differentiate which service does the code belongs to. To accomplish this, Blaze will only accept and only load services with the following project structure:

```bash
├── services
│ ├── [SERVICE_NAME] # any given name for the service, will be used if the name params is not defined in the service `index` file
│ ├── ├── [ANY_FILE_FOLDER] # any file/folder that specifically used for the service
│ ├── ├── index.[js,ts] # starting point of the service itself
├── [ANY_FILE_FOLDER] # any file that can be used between services
├── index.[js,ts] # starting point of the whole app, will be used to load the services
```

By following the above structures, Blaze can easily determine which file are categorized as a service or which file are categorized as a non-service code. In-case you don't want to put the whole code for your service into its folder, you can just do the following example:

```bash
├── services
│ ├── [SERVICE_NAME.[js,ts]] # any given name for the service, will be used if the name params is not defined in the service `index` file
├── [ANY_FILE_FOLDER] # any file that can be used between services
├── index.[js,ts] # starting point of the whole app, will be used to load the services
```

Please keep in mind that when you want to load the service, you just need to pass the path of your `services` folder to the `initializeServices` function.

```ts
import path from 'node:path'
import { initializeServices, Blaze } from '@busy-hour/blaze`

const rootPath = path.resolve(__dirname, '..')
const servicePath = path.resolve(rootPath, 'test/services')

const router = new Blaze({
 path: servicePath, // The path of the service that need to be loaded
 autoStart: true, // Call onStarted on every loaded service when all the services loaded
})

```