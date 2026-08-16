## 2025-02-12 - Jetpack Compose Custom Semantics for PointerInput Interaction
**Learning:** In Jetpack Compose, using low-level pointerInput or detectTapGestures to capture touches/holds skips standard accessibility bindings (like Role.Button, onClick action, and disabled states) normally provided by Modifier.clickable. Screen readers (like TalkBack) will fail to recognize these as buttons, cannot toggle disabled states, and cannot trigger custom clicks.
**Action:** Always add an explicit .semantics block when building custom-drawn interactive elements. Declare role = Role.Button, specify disabled() when appropriate, set selected state if toggleable/pill, and provide a semantic onClick action mapped to the custom touch triggers.

## 2025-05-20 - Jetpack Compose Unified Toggle Target & Accessibility for Switches
**Learning:** In Jetpack Compose, having a standalone `Switch` alongside a `Text` label creates small touch targets and causes screen readers to read the label and switch separately.
**Action:** Apply `Modifier.toggleable` with `role = Role.Switch` on the parent `Row` and set `onCheckedChange = null` on the child `Switch`. This unifies the accessibility node for screen readers and expands the interactive touch target to the entire row.
