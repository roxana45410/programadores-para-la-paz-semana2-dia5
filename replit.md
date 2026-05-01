# Programadores para la Paz - Semana 2, Día 5

## Project Overview
Educational activity for the "Programadores para la Paz" program. The goal is to build and refine a basic community participation web form ("Formulario Participa") with a focus on accessibility, clear language, and responsible data management.

## Tech Stack
- **Frontend:** Plain HTML5 and CSS3 (no frameworks or build tools)
- **Server (dev):** Python's built-in HTTP server (`python3 -m http.server`)
- **Deployment:** Static site

## Project Structure
```
semana2/           # Main working directory
  index.html       # "Formulario Participa" form
  styles.css       # Form styling
  checklist-accesibilidad.txt   # Accessibility checklist
  reflexion-verificacion.txt    # Reflection document
instrucciones/     # Educational guides
  guia-practica-semana2-dia5.txt
README.md          # Project instructions and Git workflow rules
```

## Running the App
The app is served via Python's HTTP server on port 5000 pointing to the `semana2/` directory.

**Workflow:** `Start application` → `python3 -m http.server 5000 --directory semana2`

## Deployment
Configured as a **static** deployment with `publicDir: semana2`.

## Notes
- Students must create a personal branch (`nombres_apellidos`) and never commit to `main`.
- Evidence is submitted via `git push` of the personal branch to GitHub.
