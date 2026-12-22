# Registro de cambios

Los cambios de cada versión publicada de `claude-skills-exporter`. La fecha es la de su [release](https://github.com/novanoticia/claude-skills-exporter/releases). Este registro empieza en la 1.1.0, la primera con release; las versiones 1.0.x no tienen notas.

## Sin publicar

- Se añade este registro de cambios.

## [1.2.2](https://github.com/novanoticia/claude-skills-exporter/releases/tag/v1.2.2) — 2026-11-25

- Protege las credenciales al exportar: rechaza las URL HTTP(S) con credenciales, consulta o fragmento, y excluye del zip y de la carpeta los archivos que el detector identifica como sensibles ([#42](https://github.com/novanoticia/claude-skills-exporter/pull/42)).
- La matriz muestra por separado los modos de instalación de un destino cuando sus estados difieren ([#36](https://github.com/novanoticia/claude-skills-exporter/pull/36)).
- README con inicio rápido e índice ([#39](https://github.com/novanoticia/claude-skills-exporter/pull/39)).
- El repositorio pasa a revisar los cambios con Mistral Review v1.7.

## [1.2.1](https://github.com/novanoticia/claude-skills-exporter/releases/tag/v1.2.1) — 2026-11-19

- Las listas dentro de `metadata` ya no hacen desaparecer `metadata`: salen como texto JSON, igual que `depends`, y se conservan las claves hermanas.
- Una `compatibility` escrita como lista se exporta unida con comas y el cambio se anota en el `SKILL.md`.
- Lo que el lector de frontmatter no sabe leer (mapas de más de un nivel, bloques que mezclan lista y mapa, `license` o `compatibility` que no son texto) ya no se pierde en silencio: el informe lo nombra con el aviso `frontmatter-ignorado`.

## [1.2.0](https://github.com/novanoticia/claude-skills-exporter/releases/tag/v1.2.0) — 2026-11-17

- Varios `SKILL.md`: dos en la misma carpeta abortan la exportación; uno anidado en otra skill viaja en el zip y genera el aviso `skill-anidada`.
- `name`, `depends` y `compatibility` se ajustan a los límites del estándar Agent Skills. `depends` se guarda como JSON bajo `metadata`, y hay un aviso nuevo, `compatibility-larga`.
- El frontmatter exportado conserva el tipo y el valor de los escalares, ya no lleva barras de escape y entrecomilla los valores sexagesimales como `1:30`.
- Los límites de paquete incumplidos aparecen en la matriz y cuentan para `--fail-on`.
- ChatGPT: la documentación separa lo probado de lo supuesto, y la matriz declara por modo de instalación qué está verificado. Primera prueba manual registrada: el zip se instala en ChatGPT web (ver [pruebas manuales](docs/pruebas-manuales.md)). Tope del zip: 780 MiB.
- Revisión automática de PR con Mistral, y OpenRouter opcional, en el CI.

## [1.1.0](https://github.com/novanoticia/claude-skills-exporter/releases/tag/v1.1.0) — 2026-10-15

- Catálogos en español, inglés y francés.
- El zip publicado contiene solo la distribución instalable: excluye los fixtures de seguridad, las pruebas y la documentación de desarrollo.

---

Elaborado con asistencia de IA; requiere revisión humana.
