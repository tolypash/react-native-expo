---
name: react-native-expo
description: React Native + Expo best practices. 117 rules across 12 categories covering keyboard handling, state management, avoiding useEffect, stylesheets, navigation, components, TypeScript, imports, performance, forms, hooks, and architecture. Use when writing, reviewing, or debugging React Native or Expo code.
license: MIT
metadata:
  author: tolypash
  version: "1.0.0"
---

# React Native + Expo

117 rules across 12 categories for building fast, maintainable React Native and Expo apps.

---

## KEYBOARD

1. Always account for the keyboard — never let it cover focused inputs.
2. Use `KeyboardAvoidingView` with `behavior="padding"` on iOS.
3. Set `android:windowSoftInputMode="adjustResize"` in `AndroidManifest.xml` rather than handling it in JS.
4. Extract keyboard logic into a `useKeyboardAvoiding` hook — never scatter `Keyboard` listeners across components.
5. Platform-split keyboard events: use `keyboardWillShow`/`keyboardWillHide` on iOS, `keyboardDidShow`/`keyboardDidHide` on Android.
6. Always clean up keyboard listeners — return the unsubscribe function from the hook's teardown.
7. Never assume keyboard height is constant. Read it from the event's `endCoordinates.height`.
8. Use `Reanimated` for keyboard avoidance animations — RN's `Animated` runs on the JS thread and drops frames.
9. Never nest `KeyboardAvoidingView` inside a `ScrollView`. Use `KeyboardAwareScrollView` from `react-native-keyboard-aware-scroll-view` instead.
10. Add `keyboardShouldPersistTaps="handled"` to every `ScrollView` and `FlatList` that contains inputs.
11. Dismiss the keyboard before navigating — call `Keyboard.dismiss()` in the handler, before `navigation.navigate()`.
12. On multi-field forms, use `ref` + `onSubmitEditing` to advance focus automatically — never make the user tap each field.
13. Set `returnKeyType` intentionally: `"next"` mid-form, `"done"` or `"search"` on the last field.

---

## STATE

1. Use a reactive state library (Valtio, Zustand, Jotai) — never lift all state into the React tree.
2. Read state with `useSnapshot()` (Valtio) or `useStore()` (Zustand) in components — never read the proxy/store directly during render.
3. Mutate state in the store, not in components. Components call store actions.
4. Persist state by subscribing to store changes (e.g. `subscribe()`), not via `useEffect` watching state.
5. Derive computed values inline or with selectors — never sync derived values with `useEffect`.
6. Keep UI state local (`useState`) — only promote to global store when multiple components need it.
7. Split stores by domain (e.g. `sessionState`, `locationState`, `globalState`) — never a single monolithic store.
8. Never put non-serializable values (functions, class instances) in persisted state.
9. Hydrate state from storage synchronously before the first render — avoid a flash of stale or empty UI.
10. Reset domain state explicitly on logout or session end — never rely on component unmount to clean up global state.
11. Never derive state from props with `useState` — compute it inline or with `useMemo`.
12. Use `subscribeKey()` or fine-grained subscriptions to avoid over-triggering side effects.

---

## EFFECTS (No useEffect)

1. The default answer to "where does this side effect go?" is: not in `useEffect`.
2. Use event handlers (`onPress`, `onSubmit`, `onChange`) for user-triggered side effects.
3. Use store subscriptions for state-change-triggered side effects.
4. Use library-provided hooks (`useFocusEffect` for screen focus, `useAppState` for app lifecycle) instead of recreating them with `useEffect`.
5. Never use `useEffect` to sync two pieces of state — derive one from the other, or use a store action.
6. If you reach for `useEffect` + `setState` together, stop. Refactor to derived state or a store action.
7. Acceptable `useEffect` uses: (a) setting up imperative third-party APIs with no hook equivalent, (b) subscribing to external event emitters with cleanup. That's it.
8. Never use `useEffect` + `useState` as a data-fetching pattern. Use React Query, SWR, or load directly into the store.
9. Race conditions in `useEffect` data fetching are a signal of the wrong pattern — move fetching to the store.
10. Every `useEffect` in your codebase should have a comment explaining why it can't be avoided. Treat it as a code smell.

---

## STYLESHEETS

1. Always use `StyleSheet.create()` — never pass object literals as style props (they are re-created every render).
2. Define `StyleSheet.create()` at the bottom of the file, after the component, never inside the component function.
3. Use a `makeStyles` factory for styles that depend on props or theme values — never compute styles inline in JSX.
4. Centralize all colors in a `Colors` constant — never hardcode hex values in component files.
5. Centralize spacing and breakpoint values in a `Layout` constant — never hardcode magic numbers.
6. React Native uses density-independent points — never think in `px`.
7. Group style properties consistently: layout (flex, position) → box model (width, height, padding, margin) → visual (background, border, shadow) → typography (font, color) → transform.
8. Use breakpoints for responsive design, not device detection. Design for `sm`, `md`, `lg`, `xl` viewports.
9. Extract repeated style values (e.g. `borderRadius: 8`, `padding: 16`) into shared layout constants.
10. Avoid `StyleSheet.flatten()` at render time — it negates the performance benefit of `StyleSheet.create()`.
11. Use a `useThemeColor()` hook for dark/light mode colors — never conditionally swap colors manually in components.
12. Never write a `StyleSheet.create()` inside a component function — always at module scope.

---

## NAVIGATION

1. Type all navigation stacks with TypeScript param lists — never use `any` for navigation types.
2. Use screen-specific prop types: `type Props = NativeStackScreenProps<RootStackParamList, "ScreenName">`.
3. Only pass serializable params through navigation — no functions, class instances, or objects with methods.
4. Use `useNavigation()` and `useRoute()` hooks in nested components instead of drilling navigation props.
5. Never navigate inside `useEffect` — navigate in event handlers or in response to store state.
6. Guard auth-required screens with conditional stack rendering based on auth state, not runtime `navigate()` calls.
7. Define all route names as a TypeScript union or enum — never inline string literals for route names.
8. Use `useFocusEffect` (not `useEffect`) for logic that runs when a screen gains focus.
9. Always handle the case where route params may be `undefined` — validate at the screen entry point.
10. Use `navigation.replace()` for transitions where going back makes no sense (post-login, post-onboarding).

---

## COMPONENTS

1. One component per file. Default export is the component.
2. Keep components under 200 lines — extract logic into custom hooks, UI into sub-components.
3. Name the component's props interface `IProps` (or `Props`). Extend library prop types where appropriate.
4. Separate business logic from UI — logic lives in a custom hook, UI in the component.
5. Prefer composition over configuration: use `children` and render props over a long list of boolean flags.
6. Never define a component inside another component — always at module scope.
7. Use `forwardRef` when a parent needs imperative control (focus, scroll, measure).
8. Use `Pressable` over `TouchableOpacity` for new interactive components.
9. Every list item must have a stable `key` — never use array index as key for dynamic lists.
10. Use `FlatList` or `SectionList` for all lists of unknown length — never `ScrollView` + `.map()`.
11. Memoize with `React.memo` only when profiling reveals unnecessary re-renders — don't pre-optimise.
12. Provide sensible defaults for optional props — avoid forcing callers to pass boilerplate.

---

## HOOKS

1. Extract any component logic that uses more than one hook into a custom hook.
2. Always prefix custom hooks with `use` — no exceptions.
3. A hook should do one thing. Split hooks with multiple concerns.
4. Never return JSX from a hook.
5. Hooks are not stores — don't use them to share global mutable state.
6. Data fetching, subscriptions, and timers belong in custom hooks, not in component bodies.
7. Return stable references — memoize callbacks with `useCallback` and expensive values with `useMemo` when they are used as dependencies.
8. Prefer `useReducer` over multiple related `useState` calls when local state has multiple sub-values.
9. Always annotate custom hook return types explicitly — don't rely solely on inference.
10. Never call a hook conditionally. If behaviour is conditional, move the condition inside the hook.

---

## TYPESCRIPT

1. Enable `strict` mode in `tsconfig.json` — no exceptions.
2. Never use `any`. Use `unknown` for truly unknown types and narrow with type guards.
3. Prefix interface names with `I` (e.g. `IUser`, `ICartItem`) for consistency.
4. Use discriminated unions over boolean flags: `type Status = "idle" | "loading" | "success" | "error"`.
5. Annotate all async function return types explicitly: `Promise<IOrder>` not `Promise<any>`.
6. Avoid type assertions (`as`) — fix the underlying type. If unavoidable, leave a comment explaining why.
7. Use `satisfies` to validate that objects conform to a type while preserving literal types.
8. Use `zod` or similar at system boundaries (API responses, route params, AsyncStorage) for runtime validation.
9. Co-locate types with the code that uses them — only move to `/types` when shared across multiple domains.
10. Prefer named interfaces over inline object types for anything more than two properties.

---

## IMPORTS

1. Order imports: React → React Native → third-party → internal absolute → relative.
2. Prefer Expo modules over raw React Native modules when an equivalent exists.
3. Use absolute imports for cross-domain modules, relative imports within a feature folder.
4. Never import a default export under a name different from its exported identifier.
5. Remove all unused imports — enforce with `unused-imports/no-unused-imports` ESLint rule.
6. Never use `import *` — always use named imports.
7. Barrel files (`index.ts`) are fine for a feature's public API — don't barrel-export everything blindly.
8. Never import from deep internal paths of third-party libraries — use the public API.

---

## PERFORMANCE

1. Profile before optimising — use Flipper, React DevTools Profiler, or `react-native-performance` to find real bottlenecks.
2. Avoid anonymous function props on frequently-rendered components — use `useCallback`.
3. Use `useMemo` only for genuinely expensive computations — not for every derived value.
4. Keep state as local as possible — the fewer components that re-render, the better.
5. Provide `getItemLayout` to `FlatList` for fixed-height items to skip measurement overhead.
6. Set `removeClippedSubviews={true}` on long lists to reduce off-screen render cost.
7. Never run synchronous expensive work during render — move it to a memoised value or background task.
8. Prefer `Reanimated` worklets for animations — they run on the UI thread and never block JS.
9. Lazy-load heavy screens with dynamic `import()` or Expo Router's lazy route support.
10. Debounce or throttle handlers that fire rapidly: text change, scroll, resize.

---

## FORMS & INPUTS

1. Always use controlled inputs (`value` + `onChangeText`) — never uncontrolled inputs in React Native.
2. Validate on submit, not on every keystroke — show errors only after the first attempt.
3. Show one error per field at a time — the most relevant one, not a list.
4. Never disable the submit button to signal invalid state — let users try and show clear errors.
5. Use `secureTextEntry` for all password fields.
6. Use `autoCapitalize="none"` and `autoCorrect={false}` for email and username inputs.
7. Set `keyboardType` to match the data: `email-address`, `numeric`, `phone-pad`, `decimal-pad`.
8. Label every input — never use placeholder text as the sole label (it disappears on focus).
9. Provide specific, actionable error messages: "Email is already in use" not "Invalid input".
10. Group related fields visually — physical proximity implies logical relationship.

---

## ARCHITECTURE

1. Organise by feature/domain (`/features/checkout/`) not by type (`/components/`, `/hooks/`, `/screens/`).
2. Keep shared utilities in `/utils`, shared components in `/components`, shared types in `/types`.
3. Never import from a sibling feature's internals — only from its public `index.ts`.
4. Screens are thin: they compose components and connect to state. Business logic does not live in screens.
5. All network/API calls live in a dedicated `/api` layer — never fetch directly from components or hooks.
6. Centralise constants (colors, spacing, routes, breakpoints) — never scatter literals across the codebase.
7. Business logic belongs in stores or service modules — not in components, not in hooks unless it is purely UI logic.
8. Use environment variables for all values that differ between environments. Never hardcode.
9. Never commit secrets or API keys — use Expo's `extra` config or environment-specific `.env` files.
10. Record non-obvious architectural decisions in an ADR — a brief comment in a `/decisions` file is enough.
