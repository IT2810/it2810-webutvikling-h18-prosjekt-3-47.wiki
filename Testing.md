## Jest
- create-react-app kommer med Jest inkludert.
- Jest importeres globalt under testing.
### Kommando: 
- npm test
### Oppsett og opprydning:
1. beforeAll()
2. beforeEach()
3. test() / it()
4. afterEach()
5. AfterAll()
### Snapshot testing:
Vi ser om snapshot av html er det samme etter vi kjører koden. Dette er nyttig i code reviews.
#### Shallow rendering
Tester bare komponenten for seg selv og ikke barna.
### Unit testing:
- Gjøres som andre programmeringsspråk (Java f.eks.).
- Engelskspråklig syntax: expect(answer).toBe(true)
- Lurt å flytte logikk ut av komponenten.
### Test coverage:
#### Kommando:
- npm test -- --coverage
- cd coverage/lcov-report
- python3 -m http.server

## Enzyme - Interaksjon med komponenter.
### Installasjon:
- npm install --save-dev enzyme enzyme-adapter-react-16
### Metoder:
#### shallow()
- kaller constructor() og render()
- rendrer ikke child-komponenter.
#### mount()
- Kaller componentDidMount() og componentDidUpdate()
- Full rendering av child-komponenter.
#### render()
- Kaller kun render()
- Full rendering av child-komponenter.

## Linker for testing:
- Jest: https://jestjs.io/docs/en/getting-started
- Snapshot testing: https://jestjs.io/docs/en/snapshot-testing
- react-test-renderer: https://reactjs.org/docs/test-renderer.html
- Jest + React native: https://jestjs.io/docs/en/tutorial-react-native

## Tutorial for jest:
- https://www.youtube.com/watch?v=7r4xVDI2vho