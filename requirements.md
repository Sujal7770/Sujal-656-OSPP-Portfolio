# Requirements — First Fit Memory Allocation Lab

## User-provided identity

Display the following student details on the website:
- Name: Sujal Sawkar
- Roll No: 656
- USN: 01FE25BCS416

## Product requirements

- Provide a home/learning section explaining First Fit memory allocation, its process, applications, significance, advantages, disadvantages, and comparison with other strategies.
- Provide a simulator section where users can configure 1–20 free memory blocks with sizes in KB.
- Provide an editable ordered process list with insertion, removal, and custom process sizes.
- Apply First Fit: each process must be assigned to the first currently free block large enough for it; leftover space remains available.
- Show an allocation results table with process, size, assigned block, and allocation status.
- Show a step-by-step trace of block checks and allocation decisions.
- Show memory-use bars for used and remaining space in every block.
- Show a draggable 3D visualization of blocks and process placement, including waiting processes.
- Provide a load-example action for quick demonstration.
- Keep the experience usable on desktop and mobile widths and respect reduced-motion preferences.

## Platform constraints

- Implement as a managed Web project with a static frontend and no backend services.
- Serve the root page and `/manus-routes.json` from the project.
- Keep the implementation self-contained and runnable with the declared development command.
