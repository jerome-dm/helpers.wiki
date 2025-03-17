# Flow

Une librairie de chaînage fonctionnel pour TypeScript permettant de manipuler des données de manière élégante, avec support des opérations synchrones et asynchrones.

## Installation

Copier le fichier [flow.ts](https://github.com/jerome-dm/helpers/blob/main/flow.ts) dans votre codebase

```typescript
import { flow } from './flow'
```

## Utilisation

### Création d'un flow

```typescript
const f = flow(initialValue)
```

### Méthodes disponibles

#### `pipe<R>(transformer, ...args)`
Transforme la valeur en utilisant une fonction ou une valeur constante.

```typescript
flow(5)
  .pipe(x => x * 2)
  .get() // 10
```

#### `tap(fn)`
Exécute une fonction avec la valeur actuelle sans modifier le flow.

```typescript
flow(5)
  .tap(console.log)
  .get() // Affiche 5, retourne 5
```

#### `map<R>(fn)`
Transforme la valeur en utilisant une fonction.

```typescript
flow([1, 2, 3])
  .map(x => x * 2)
  .get() // [2, 4, 6]
```

#### `filter(predicate)`
Filtre la valeur selon un prédicat.

```typescript
flow(10)
  .filter(x => x > 5)
  .get() // 10
```

#### `delay(ms)`
Ajoute un délai d'exécution (rend le flow asynchrone).

```typescript
await flow(5)
  .delay(1000)
  .get() // Retourne 5 après 1 seconde
```

### Gestion des erreurs

```typescript
flow(Promise.reject(new Error('Test')))
  .catch(error => console.error(error))
```

### Variables spéciales

- `flow.$` : Valeur courante dans le contexte
- `flow.$orig` : Retourne la valeur originale
- `flow.$both` : Retourne un tableau contenant le résultat et la valeur originale

## Types

```typescript
interface FlowInterface<T, IsAsync extends boolean> {
  get(): IsAsync extends true ? Promise<T> : T
  pipe<R>(transformer: ((value: T, ...args: unknown[]) => R | Promise<R>) | R, ...args: unknown[]): Flow<R, IsAsync>
  catch(errorHandler: (error: Error) => void): Flow<T, IsAsync>
  tap(fn: (value: T) => void): Flow<T, IsAsync>
  map<R>(fn: (value: T) => R): Flow<R, IsAsync>
  filter(predicate: (value: T) => boolean): Flow<T | null, IsAsync>
  delay(ms: number): Flow<T, true>
  retry(attempts: number): Flow<T, IsAsync>
  when(condition: boolean | ((value: T) => boolean), thenFn: ((value: T) => T | Promise<T>), elseFn?: ((value: T) => T | Promise<T>)): Flow<T, IsAsync>
}
```
# Exemples d'utilisation de Flow

## Utilisation basique

```typescript
// Transformation simple
flow(5)
  .pipe(x => x * 2)
  .get() // 10

// Chaînage de transformations
flow('hello')
  .pipe(s => s.toUpperCase())
  .pipe(s => `${s}!`)
  .get() // 'HELLO!'
```

## Gestion async/await

```typescript
// Avec Promise
await flow(Promise.resolve(42))
  .pipe(x => x + 1)
  .get() // 43

// Avec delay
await flow(10)
  .delay(1000)
  .pipe(x => x * 2)
  .get() // 20 après 1 seconde
```

## Méthodes utilitaires

```typescript
// tap pour debug
flow([1, 2, 3])
  .tap(console.log) // affiche [1, 2, 3]
  .get()

// map sur collection
flow([1, 2, 3])
  .map(x => x * 2)
  .get() // [2, 4, 6]

// filter
flow([1, 2, 3, 4])
  .filter(x => x % 2 === 0)
  .get() // [2, 4]
```

## Gestion d'erreurs

```typescript
// Avec catch
flow(Promise.reject(new Error('Oups')))
  .catch(error => console.error(error))
  .get() // undefined

// Avec retry
flow(async () => {
  throw new Error('Tentative échouée')
})
.retry(3)
.get() // Réessaie 3 fois
```

## Conditions

```typescript
// when avec condition booléenne
flow(5)
  .when(true, x => x * 2, x => x / 2)
  .get() // 10

// when avec prédicat
flow(42)
  .when(
    x => x > 40,
    x => x + 10,
    x => x - 10
  )
  .get() // 52
```

## Variables spéciales

```typescript
// Accès à la valeur courante
flow(5)
  .pipe(() => flow.$ as number * 2)
  .get() // 10

// Retour valeur originale
flow(5)
  .pipe(x => x * 2, flow.$orig)
  .get() // 5

// Retour des deux valeurs
flow(5)
  .pipe(x => x * 2, flow.$both)
  .get() // [10, 5]
```

## Contexte personnalisé

```typescript
// Avec this personnalisé
const ctx = { multiplier: 2 }
flow(5)
  .pipe(
    function (this: typeof ctx, x: number) {
      return x * this.multiplier
    },
    { this: ctx }
  )
  .get() // 10

// Avec args personnalisés
flow(5)
  .pipe(
    (x: number, y: number) => x * y,
    { args: [5, 2] }
  )
  .get() // 10
```