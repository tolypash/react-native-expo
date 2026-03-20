---
name: react-native-expo
description: >
  React Native + Expo best practices and anti-patterns. Use when writing, reviewing,
  or refactoring React Native or Expo code. Covers keyboard handling, state management,
  useEffect avoidance, StyleSheet patterns, type-safe navigation, component structure,
  performance, forms, accessibility, error handling, and images. Triggers on tasks
  involving React Native components, Expo modules, mobile UI, or cross-platform
  mobile development.
license: MIT
metadata:
  author: tolypash
  version: "1.0.0"
---

# React Native + Expo

76 rules across 11 categories for building fast, maintainable React Native and Expo apps.

## When to Apply

Reference these rules when:
- Writing or reviewing React Native components
- Handling keyboard interactions and text inputs
- Managing state with external stores (Valtio, Zustand, Jotai)
- Debugging unnecessary re-renders or animation jank
- Setting up navigation stacks with React Navigation or Expo Router
- Building forms, lists, or image-heavy screens
- Auditing accessibility or error handling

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
3. Persist state by subscribing to store changes, not by watching state in `useEffect`.
4. Never put non-serializable values (functions, class instances, refs) in persisted state.
5. Hydrate state from storage before the first render — avoid a flash of empty or stale UI.
6. Reset domain state explicitly on logout or session end — never rely on unmount to clean up global state.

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

1. Keep components under 200 lines — extract logic into hooks, UI into sub-components.
2. Never define a component inside another component — always at module scope.
3. Use `Pressable` over `TouchableOpacity` for new interactive elements.
4. Use `FlatList` or `SectionList` for lists of unknown length — never `ScrollView` + `.map()`.
5. Wrap every screen in `SafeAreaView` or use `useSafeAreaInsets()` — never let content render behind the notch, status bar, or home indicator.
6. Use `useSafeAreaInsets()` over `SafeAreaView` when you need fine-grained control — e.g. applying insets to only the top or bottom.

---

## PERFORMANCE

1. Provide `getItemLayout` to `FlatList` for fixed-height items to skip measurement.
2. Set `removeClippedSubviews={true}` on long lists to reduce off-screen rendering.
3. Use Reanimated worklets for animations — they run on the UI thread and never block JS.
4. Lazy-load heavy screens with dynamic `import()` or Expo Router lazy routes.

---

## FORMS & INPUTS

1. Use controlled inputs (`value` + `onChangeText`) — React Native does not support uncontrolled inputs well.
2. Set `autoCapitalize="none"` and `autoCorrect={false}` on email and username inputs.
3. Match `keyboardType` to the data: `email-address`, `numeric`, `phone-pad`, `decimal-pad`.

---

## ACCESSIBILITY

1. Add `accessibilityLabel` to every interactive element that lacks visible text.
2. Add `accessibilityRole` to all interactive elements: `"button"`, `"link"`, `"checkbox"`, `"search"`.
3. Set `accessibilityState` for toggleable elements: `{ checked, disabled, selected, expanded }`.
4. Use `accessibilityHint` sparingly — only when the result of the action is not obvious from the label.
5. Group related elements with `accessible={true}` on the container so screen readers treat them as one unit.
6. Support dynamic text sizes — use relative font sizes and never clip text containers with fixed heights.

---

## ERROR HANDLING

1. Wrap every navigation stack in an Error Boundary — never let a JS error crash the entire app.
2. Implement a crash recovery screen in the root Error Boundary — offer a "restart" action, not a white screen.
3. Handle all Promise rejections — unhandled rejections silently vanish in React Native.
4. Guard against crash loops: if the app crashes on startup repeatedly, reset persisted state and notify the user.

---

## IMAGES & ASSETS

1. Use `expo-image` instead of React Native's `Image` — it has built-in caching, blur hash placeholders, and better performance.
2. Always specify `width` and `height` (or `aspectRatio`) on images — undefined dimensions cause layout thrashing.
3. Use `contentFit` (`cover`, `contain`) instead of `resizeMode` with `expo-image`.
4. Serve appropriately-sized images — never load a 4000px source for a 200pt thumbnail.
5. Use `placeholder` (blur hash or thumb hash) for network images to prevent layout shift while loading.
