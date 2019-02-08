The javascript is where the real programming happens. It's just that javascript is a black magic with poor efficiency. Here's what ours does:

Initialization
1. Creates a firstgen array initialized with all zeros
2. Seeds the array with a 1 or black cell at the 200th index
3. Creates an array of all 160000 cells we're going to display
4. Puts the first seeded array into the all cells array called cells

Apply Rules
5. For every generation, for every cell, we check which rule applies
6. The corresponding cell, 400 cells down in the next generation is changed according to the rule
7. It shifts down 400 cells to do the next generation
8. Note that there are special rules for the edges

Populate Squares
9. Once cells is populated with 0s or 1s it adds the squares to the html. The squares have an internal data of 0 or 1 which the css will see and color.