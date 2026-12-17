# Tidy layers

## Rules

1. **Remove hidden layers.** Delete every layer with `visible === false` in scope, unless it is a component instance or sits inside one. Hidden layers inside instances belong to the component and stay.
   - **Exception:** inside the "Leading" and "Trailing" slots of a ".Content header" instance, delete hidden and unused layers so each slot holds only what is shown. Keep the slots themselves, even when 1 is empty or hidden.
2. **No default layer names.** Rename any layer still carrying a Figma default name ("Frame", "Frame 12", "Group 3", "Rectangle 1" and similar) to a short name for its role or content, for example "Card header" or "Actions".

## Flag instead of changing

- A hidden layer that is a prototype target or is otherwise referenced.
- A default-named layer whose role is unclear, so a name would be a guess.

## Verify

Compare screenshots from before and after and confirm the visible result is unchanged. Report layers removed, layers renamed (old to new), and anything flagged.
