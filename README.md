# Skills de Luciana Dorrey

Lo que se ve en lucianadorrey.com/skills.

## Instalar

En Claude Code, Cursor o Codex:

```
npx skills@latest add muyamarillotodo/lucianadorrey-skills
```

En la app de Claude: descargá el .zip desde lucianadorrey.com/skills y subilo en Personalizar › Skills.

## Skills

- `skills/segunda-mirada`: revisa lo que otro chat o agente propuso contra el pedido original y propone el siguiente nivel.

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
