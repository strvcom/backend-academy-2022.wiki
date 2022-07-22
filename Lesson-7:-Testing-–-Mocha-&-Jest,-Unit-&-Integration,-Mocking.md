> Speaker: [Jan Jedlicka](https://www.linkedin.com/in/honzajedlicka/)

## Materials

* [Recording](https://drive.google.com/file/d/1okN43JyJry0z3sZkomBaHMlp8zGFKukB/view)
* [Slides](https://drive.google.com/file/d/1R5MdvNHw9MCD2s07YqSGCoxyLn9EtN4Z/view)

## Resources

* [Mocha](https://mochajs.org/)
* [Jest](https://jestjs.io/)

### Additional libs for testing with Mocha
* [Chai](https://www.chaijs.com/)
* [Sinon](https://sinonjs.org/)
* [nyc](https://github.com/istanbuljs/nyc)
* [mocha-snaphots](https://www.npmjs.com/package/mocha-snapshots)

### Mocha with TypeScript
There is a thin wrapper called ts-mocha which allows you to run TypeScript tests without any additional project setup
* [ts-mocha](https://www.npmjs.com/package/ts-mocha)

Otherwise, assuming you have already configured TypeScript in your project, with a valid tsconfig etc. 
Then first you need to make sure you have also `ts-node` and `tsconfig-paths` installed.
Finally to get you going make a `.mocharc.yml` config file containing at least:
```
recursive: true
extension:
  - ts

require:
 - 'ts-node/register/transpile-only'
 - 'tsconfig-paths/register'
```

### Jest with TypeScript
For Jest there is a [ts-jest](https://github.com/kulshekhar/ts-jest) transformer

Just follow the Getting started steps - install, do the `npx ts-jest config:init`, and then run Jest as usual

More can be also found in the official [Jest docs](https://jestjs.io/docs/getting-started#via-ts-jest)

## Homework

Take your previous homework or any other BE project with API, choose one of testing frameworks and try to write both unit & integration tests. After that, try to generate a code coverage report and see which parts of your API you tested and which one you've missed. 😉