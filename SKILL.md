---
name: react-native-expo
description: React Native + Expo best practices. 133 rules across 14 categories covering keyboard handling, state management, avoiding useEffect, stylesheets, navigation, components, hooks, TypeScript, imports, performance, forms, accessibility, error handling, and images. Use when writing, reviewing, or debugging React Native or Expo code.
license: MIT
metadata:
  author: tolypash
  version: "1.0.0"
---

# React Native + Expo

133 rules across 14 categories for building fast, maintainable React Native and Expo apps.

---

## KEYBOARD

1. Always account for the keyboard — never let it cover focused inputs.
2. Use `KeyboardAvoidingView` with `behavior="padding"` on iOS.
3. Set `android:windowSoftInputMode="adjustResize"` in `AndroidManifest.xml` rather than handling keyboard offset in JS on Android.
4. Centralize keyboard handling in a `useKeyboardAvoiding` hook — never scatter `Keyboard` listeners across components.
5. Use platform-correct events: `keyboardWillShow`/`keyboardWillHide` on iOS, `keyboardDidShow`/`keyboardDidHide` on Android.
6. Always clean up keyboard listeners in the hook's teardown.
7. Never hardcode keyboard height — read it from the event's `endCoordinates.height`.
8. Use Reanimated for keyboard avoidance animations — the core `Animated` API runs on the JS thread and drops frames.
9. Never nest `KeyboardAvoidingView` inside a `ScrollView` — use a keyboard-aware scroll view instead.
10. Set `keyboardShouldPersistTaps="handled"` on every `ScrollView` and `FlatList` that contains inputs.
11. Dismiss the keyboard before navigating to avoid layout flicker on transition.
12. Chain multi-field forms with `ref` + `onSubmitEditing` to advance focus, and set `returnKeyType` to `"next"` mid-form, `"done"` on the last field.

---

## STATE

1. Use a state management library outside the React tree — don't lift all state through Context and props.
2. Access store state through the library's React hook (selectors, snapshots) — never read the raw store during render.
3. Mutate state through store actions, not in components.
4. Persist state by subscribing to store changes, not by watching state in `useEffect`.
5. Derive computed values inline or with selectors — never sync derived values into separate state.
6. Keep UI-only state local with `useState` — promote to the store only when multiple components need it.
7. Split stores by domain — never a single monolithic store.
8. Never put non-serializable values (functions, class instances, refs) in persisted state.
9. Hydrate state from storage before the first render — avoid a flash of empty or stale UI.
10. Reset domain state explicitly on logout or session end — never rely on unmount to clean up global state.

---

## EFFECTS

1. The default answer to "where does this side effect go?" is not `useEffect`.
2. User-triggered side effects belong in event handlers (`onPress`, `onSubmit`, `onChange`).
3. State-change side effects belong in store subscriptions, not `useEffect` watching dependencies.
4. Use library-provided hooks (`useFocusEffect`, `useAppState`) instead of recreating them with `useEffect`.
5. Never use `useEffect` to sync two pieces of state — derive one from the other or unify them.
6. Never use `useEffect` + `useState` for data fetching — use a query library or load into the store.
7. Acceptable `useEffect` uses: setting up imperative third-party APIs or subscribing to external event emitters — both with cleanup. That's it.
8. Every `useEffect` in the codebase should have a comment explaining why it can't be avoided.

---

## STYLESHEETS

1. Always use `StyleSheet.create()` at module scope, after the component — never inline style objects, never inside the component function.
2. For styles that depend on props or theme, use a factory function or styling library — never compute style objects inline during render.
3. Centralize colors in a `Colors` constant — never hardcode hex values in components.
4. Centralize spacing, radii, and breakpoint values in a `Layout` constant — never scatter magic numbers.
5. Group style properties in a consistent order: layout → box model → visual → typography → transform.
6. Use breakpoints for responsive design, not device model detection.
7. Avoid `StyleSheet.flatten()` at render time — it negates the optimization of `StyleSheet.create()`.
8. Support dark mode through a theme hook — never swap colors with inline ternaries.
9. Never use single-element style arrays (`style={[styles.container]}`) — pass the style directly.

---

## NAVIGATION

1. Type all navigation stacks with TypeScript param lists — never use `any` for navigation types.
2. Use screen-specific prop types: `type Props = NativeStackScreenProps<ParamList, "ScreenName">`.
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

1. One component per file.
2. Keep components under 200 lines — extract logic into hooks, UI into sub-components.
3. Separate business logic from UI — logic in a custom hook, rendering in the component.
4. Prefer composition over configuration: `children` and render props over long lists of boolean flags.
5. Never define a component inside another component — always at module scope.
6. Use `forwardRef` when a parent needs imperative control (focus, scroll, measure).
7. Use `Pressable` over `TouchableOpacity` for new interactive elements.
8. Every list item must have a stable `key` — never use array index for dynamic lists.
9. Use `FlatList` or `SectionList` for lists of unknown length — never `ScrollView` + `.map()`.
10. Memoize with `React.memo` only after profiling confirms unnecessary re-renders.
11. Wrap every screen in `SafeAreaView` or use `useSafeAreaInsets()` — never let content render behind the notch, status bar, or home indicator.
12. Use `useSafeAreaInsets()` over `SafeAreaView` when you need fine-grained control — e.g. applying insets to only the top or bottom.

---

## HOOKS

1. Prefix custom hooks with `use` — no exceptions.
2. A hook should do one thing. Split hooks with multiple responsibilities.
3. Never return JSX from a hook — hooks return data and callbacks, not elements.
4. Hooks are not stores — never use a hook to share global mutable state between components.
5. Data fetching, subscriptions, and timers belong in custom hooks, not inline in components.
6. Return stable references — wrap callbacks in `useCallback` and expensive values in `useMemo` when they are used as dependencies or passed to memoized children.
7. Prefer `useReducer` over multiple related `useState` calls for complex local state.
8. Never call a hook conditionally — move the condition inside the hook.

---

## TYPESCRIPT

1. Enable `strict` mode in `tsconfig.json`.
2. Never use `any` — use `unknown` and narrow with type guards.
3. Use discriminated unions over boolean flags: `type Status = "idle" | "loading" | "success" | "error"`.
4. Annotate async return types explicitly: `Promise<Order>` not `Promise<any>`.
5. Avoid type assertions (`as`) — fix the type. If unavoidable, comment why.
6. Use `satisfies` to validate objects against a type while preserving literal types.
7. Use runtime validation (zod, yup) at system boundaries: API responses, route params, storage reads.
8. Co-locate types with the code that uses them — only move to a shared `/types` directory when used across multiple domains.

---

## IMPORTS

1. Order imports: React → React Native → third-party → internal absolute → relative.
2. Prefer Expo modules over raw React Native modules when an equivalent exists.
3. Use absolute imports for cross-domain modules, relative imports within a feature folder.
4. Never import a default export under a name different from its exported identifier.
5. Remove all unused imports — enforce with an ESLint rule.
6. Never use `import *` — always use named imports.
7. Barrel files (`index.ts`) are fine for a feature's public API — don't barrel-export everything blindly.
8. Never import from deep internal paths of third-party libraries — use the public API.

---

## PERFORMANCE

1. Profile before optimizing — use React DevTools Profiler or Flipper to find real bottlenecks.
2. Avoid anonymous function props on frequently-rendered components — use `useCallback`.
3. Use `useMemo` only for genuinely expensive computations, not for every derived value.
4. Keep state as local as possible — fewer subscribers means fewer re-renders.
5. Provide `getItemLayout` to `FlatList` for fixed-height items to skip measurement.
6. Set `removeClippedSubviews={true}` on long lists to reduce off-screen rendering.
7. Never run expensive synchronous work during render — defer to `useMemo` or a background task.
8. Use Reanimated worklets for animations — they run on the UI thread and never block JS.
9. Lazy-load heavy screens with dynamic `import()` or Expo Router lazy routes.
10. Debounce or throttle rapidly-firing handlers: text change, scroll, resize.

---

## FORMS & INPUTS

1. Use controlled inputs (`value` + `onChangeText`) — React Native does not support uncontrolled inputs well.
2. Validate on submit, not on every keystroke — show errors after the first attempt.
3. Show one error per field — the most actionable one.
4. Use `secureTextEntry` for all password fields.
5. Set `autoCapitalize="none"` and `autoCorrect={false}` on email and username inputs.
6. Match `keyboardType` to the data: `email-address`, `numeric`, `phone-pad`, `decimal-pad`.
7. Label every input — placeholder text alone is not a label (it disappears on focus).
8. Write specific error messages: "Email is already in use" not "Invalid input".
9. Group related fields visually — proximity implies logical relationship.

---

## ACCESSIBILITY

1. Add `accessibilityLabel` to every interactive element that lacks visible text.
2. Add `accessibilityRole` to all interactive elements: `"button"`, `"link"`, `"checkbox"`, `"search"`.
3. Set `accessibilityState` for toggleable elements: `{ checked, disabled, selected, expanded }`.
4. Use `accessibilityHint` sparingly — only when the result of the action is not obvious from the label.
5. Group related elements with `accessible={true}` on the container so screen readers treat them as one unit.
6. Test with VoiceOver (iOS) and TalkBack (Android) — not just visual inspection.
7. Support dynamic text sizes — use relative font sizes and never clip text containers with fixed heights.
8. Never convey meaning through color alone — always pair with text, icons, or shape.

---

## ERROR HANDLING

1. Wrap every navigation stack in an Error Boundary — never let a JS error crash the entire app.
2. Implement a crash recovery screen in the root Error Boundary — offer a "restart" action, not a white screen.
3. Log errors to a remote service (Sentry, Bugsnag, Crashlytics) — `console.error` does not survive production.
4. Handle all Promise rejections — unhandled rejections silently vanish in React Native.
5. Show user-facing errors in the UI (toast, banner, inline) — never swallow errors silently.
6. Guard against crash loops: if the app crashes on startup repeatedly, reset persisted state and notify the user.

---

## IMAGES & ASSETS

1. Use `expo-image` instead of React Native's `Image` — it has built-in caching, blur hash placeholders, and better performance.
2. Always specify `width` and `height` (or `aspectRatio`) on images — undefined dimensions cause layout thrashing.
3. Use `contentFit` (`cover`, `contain`) instead of `resizeMode` with `expo-image`.
4. Serve appropriately-sized images — never load a 4000px source for a 200pt thumbnail.
5. Use `placeholder` (blur hash or thumb hash) for network images to prevent layout shift while loading.
