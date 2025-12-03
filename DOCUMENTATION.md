# Project Documentation

This document contains all the function and component documentation for the Cierra Smart Home project.

---

## File: `src/components/common/animated-section.tsx`

This file defines a reusable component for animating sections as they scroll into view.

### `AnimatedSection(props)`

A component that wraps its children in a `motion.div` from Framer Motion. It uses `react-intersection-observer` to detect when the component is in the viewport and triggers a gentle fade-in and slide-up animation.

**Parameters:**

*   `props`: The component props.
    *   `children`: `React.ReactNode` - The content to be animated.
    *   `className`: `string` (optional) - Optional additional CSS classes.

**Returns:**

*   `JSX.Element` - The animated section.

---

## File: `src/components/common/animated-text.tsx`

This file defines a component for displaying an animated text phrase that cycles through a list of strings.

### `AnimatedText(props)`

A component that displays a series of text phrases, one after another, with a fading transition effect.

**Parameters:**

*   `props`: The component props.
    *   `phrases`: `string[]` - An array of strings to cycle through.
    *   `className`: `string` (optional) - Optional additional CSS classes.
    *   `delay`: `number` (optional, default: 4000) - The delay in milliseconds between phrase changes.

**Returns:**

*   `JSX.Element` - The animated text container.

---

## File: `src/components/landing/day-in-the-life.tsx`

This file defines the "Day in the Life" section of the landing page, showcasing an interactive timeline of automated events.

### `DayInTheLife()`

The DayInTheLife component displays an interactive timeline of a typical day with Cierra. It features a clickable list of events on the left and a detailed view of the selected event on the right. The details on the right animate in and out as different events are selected.

**Returns:**

*   `JSX.Element` - The rendered "Day in the Life" section.

---

## File: `src/app/actions.ts`

### `getCommandAction(prevState, formData)`

A server action to interpret a user's voice command text. It validates the input, calls the Genkit AI flow, and returns the result or an error.

**Parameters:**

*   `prevState`: The previous state of the form action.
*   `formData`: The form data submitted by the user.

**Returns:**

*   An object containing the AI's interpretation, any errors, and the original input.

---

## File: `src/ai/flows/interpret-voice-commands.ts`

This file is responsible for interpreting voice commands to control the smart home.

### `interpretVoiceCommand(input)`

A function that takes voice input and returns an action to perform.

**Parameters:**

*   `input`: `InterpretVoiceCommandInput` - An object containing the command and userId.

**Returns:**

*   `Promise<InterpretVoiceCommandOutput>` - A promise that resolves to an object containing the action, parameters, and a natural language response.

### `InterpretVoiceCommandInput` (Type)

The input type for the `interpretVoiceCommand` function.

**Properties:**

*   `command`: `string` - The voice command to interpret.
*   `userId`: `string` - The ID of the user making the request.

### `InterpretVoiceCommandOutput` (Type)

The return type for the `interpretVoiceCommand` function.

**Properties:**

*   `action`: `string` - The action to perform (e.g., turnOnLights, playMusic).
*   `parameters`: `string` - A JSON string of parameters for the action.
*   `response`: `string` - A natural language response to the user.
