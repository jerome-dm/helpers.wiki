# Helpers DOM

Une collection d'utilitaires pour manipuler le DOM en TypeScript.

## Installation
```bash
npm i clsx tailwind-merge
```

Copier le fichier [dom.ts](https://github.com/jerome-dm/helpers/blob/main/dom.ts) dans votre codebase

```typescript
import { createElement, createTooltip, merge } from './dom'
```

## Fonctions

### createElement

Crée un élément HTML avec des attributs et un contenu optionnel.

```typescript
createElement<T = HTMLElement>(tag: string, attributes: Attributes = {}, content?: string|Element): T
```

**Exemple :**
```typescript
const button = createElement<HTMLButtonElement>('button', {
  class: 'btn',
  disabled: true
}, 'Cliquez-moi')
```

### createTooltip

Crée une infobulle pour un élément HTML.

```typescript
createTooltip(element: HTMLElement, title: string, position?: 'top' | 'right' | 'bottom' | 'left'): HTMLElement
```

**Exemple :**
```typescript
const button = createElement('button', { class: 'btn' }, 'Aide')
const buttonWithTooltip = createTooltip(button, 'Information', 'top')
```

### merge

Fusionne des classes CSS en utilisant `clsx` et `tailwind-merge`.

```typescript
merge(...classes: ClassValue[]): string
```

**Exemple :**
```typescript
const className = merge('btn', 'px-4', { 'opacity-50': disabled })
```

## Types

```typescript
type Attributes = {
  [key: string]: string | number | boolean
}

type TooltipPosition = 'top' | 'right' | 'bottom' | 'left'
```

## Dépendances

- `clsx` : Utilitaire de gestion des classes CSS
- `tailwind-merge` : Fusion intelligente des classes Tailwind CSS