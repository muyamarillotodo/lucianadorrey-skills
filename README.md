# Skills de Luciana Dorrey

Lo que se ve en lucianadorrey.com/skills.

## Agregar una skill

1. Copiar el archivo a `skills/<nombre>.skill`.
2. Sumar una entrada a `skills.json`:

```json
{
  "nombre": "skill-que-aprende",
  "titulo": "Skill que aprende",
  "resumen": "Una frase: qué hace y cuándo usarla.",
  "hace": ["Qué hace Claude con ella, en pasos cortos"],
  "archivo": "skills/skill-que-aprende.skill",
  "fecha": "2026-12-05",
  "video": "https://x.com/..."
}
```

3. Subir el cambio. Netlify publica solo.

Antes de subir una skill, revisar que no lleve nada privado: todo lo que está acá es público.
