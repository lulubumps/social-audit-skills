<h1 align="center">Instagram Audit</h1>
<p align="center"><strong>Español</strong> · <a href="README.en.md">English</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.hi.md">हिन्दी</a></p>

**De un perfil de Instagram a tres acciones y un experimento medible.**

[![Instagram](https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white)](instagram-audit/SKILL.md)
[![MIT](https://img.shields.io/badge/MIT-5B3CC4?style=for-the-badge)](LICENSE)

[Instalación](#install) · [Cómo se usa](#usage) · [Cómo funciona](#workflow) · [Caso piloto](#pilot)

## Qué incluye

- [`SKILL.md`](instagram-audit/SKILL.md) — Guía de auditoría para perfiles públicos e Insights autorizados.
- [`medicion.md`](instagram-audit/references/medicion.md) — Protocolo para comparar publicaciones y registrar datos faltantes.
- [Nate Gentile](casos/nate-gentile.md) — Línea base y seguimiento semanal de Nate Gentile.

<a id="install"></a>

## Subagentes en Codex

Desde el repositorio, `$instagram-audit` puede delegar la verificación de evidencia, la investigación, el diseño de experimentos y la revisión independiente a los cuatro [subagentes del proyecto](.codex/agents/). El agente principal integra los resultados.

## Instalación

Si ya tienes la skill instalada, invócala con `$instagram-audit`. En un proyecto local, copia la carpeta `instagram-audit/` a `.agents/skills/` y abre el proyecto en Codex.

<a id="usage"></a>

## Cómo se usa

> Usa $instagram-audit para revisar el perfil público de @nategentile7 en los últimos 30 días y proponer un experimento para llegar a gente nueva.

<a id="workflow"></a>

## Cómo funciona

Define el objetivo y el periodo. Registra enlaces, formatos y métricas con su fuente y fecha. Prioriza hasta tres acciones y propone una prueba de dos semanas con un criterio de decisión. Con datos públicos, usa señales visibles como las reproducciones. Con Insights autorizados, puedes evaluar métricas como el alcance a no seguidores.

<a id="pilot"></a>

## Casos públicos

- [Nate Gentile](casos/nate-gentile.md)
- [Erik Taveras](casos/erik-taveras.md)
- [Sherezade](casos/sherezade.md)
- [Registro del seguimiento](casos/seguimiento.md)

El piloto documenta dos publicaciones recientes a partir de una fuente secundaria. El protocolo propone cuatro semanas de seguimiento y compara Reels a la misma edad de publicación.

Los casos de estudio usan publicaciones y datos públicos de figuras públicas con fines de prueba e ilustración. La metodología, el funcionamiento y las recomendaciones de la skill son independientes de las personas elegidas. La inclusión de un perfil no implica afiliación, colaboración ni respaldo.

## Licencia

El proyecto se distribuye bajo la licencia MIT. [MIT](LICENSE).

**Descarga gratuita.** La versión oficial de Instagram Audit se distribuye gratis en este repositorio. No se ofrece a la venta ni se planea cobrar por la skill. Si alguien te cobró por la skill en sí, pide la devolución a quien te la vendió. La licencia MIT permite usar, modificar y redistribuir el proyecto, incluso con fines comerciales, conservando el aviso de copyright y el texto de la licencia.
