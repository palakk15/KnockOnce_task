# AI Usage Disclosure

This file documents how AI tools were used in building TaskFlow, as required by the assignment.

---

## Tools Used

| Tool | Purpose |
|---|---|
| **Claude (Anthropic)** | Initial scaffolding, boilerplate generation, component structure suggestions |

---

## What AI Helped With

### Boilerplate and scaffolding
- Generating the initial folder structure and file stubs (types, theme constants, validation utils)
- Writing the skeleton loader animation pattern (`Animated.loop` with pulse)
- Drafting the `AsyncStorage` session restore logic

### Code suggestions
- Zustand store shape — AI proposed the split between `useAuthStore` and `useTaskStore`; I reviewed and adjusted the optimistic toggle + revert pattern manually
- The `apiClient` Axios instance setup

---

## What I Wrote Manually

- All business logic decisions: optimistic update strategy, token expiry check, filter/search composing
- UI design choices: color palette, spacing system, the progress bar concept, tab bar shape
- The quick-templates feature on AddTaskScreen
- Navigation flow decision (auth-gated stack replacing tab navigator)
- The `btoa`/`atob` JWT simulation approach and its tradeoffs
- Error handling strategy: where to throw, where to swallow, where to show inline vs Alert
- All the copy / microcopy in the app

---

## Prompting Approach

I used Claude as a "fast first draft" tool, treating its output the same way I'd treat a Stack Overflow answer — read it, understand it, modify it to fit the actual requirements, and own it.

I did not blindly paste generated code. Every file was reviewed, and several were substantially rewritten after the initial draft (notably `DashboardScreen.tsx` and `AppNavigator.tsx`).

---

## Reflection

AI tools are genuinely useful for:
- Eliminating the blank-page problem on repetitive structure (StyleSheet objects, type definitions)
- Surfacing patterns I might not have reached for immediately (e.g. the `Animated.loop` sequence for skeleton shimmer)

They're less reliable for:
- Getting UX decisions right without context about the app's goals
- Writing navigation logic correctly across React Navigation versions
- Understanding what makes the UI feel good vs just functional

The most important skill remains knowing when the generated output is wrong — which requires actually understanding the underlying code.
