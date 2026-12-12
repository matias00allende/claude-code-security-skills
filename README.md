# Claude Code Security Skills

Colección de [Skills de Claude Code](https://docs.claude.com/en/docs/claude-code/skills)
de seguridad: ejecución y triage de escáneres, verificación TLS/SSL, seguridad
de aplicaciones que usan modelos de IA e ingeniería reversa de sistemas
heredados. Separada de la colección de propósito general
([`claude-code-skills-toolkit`](https://github.com/matias00allende/claude-code-skills-toolkit))
porque estas skills dependen de herramientas o servicios específicos y tiene
sentido evaluarlas y actualizarlas de forma independiente.

Todas son de solo lectura sobre el sistema analizado y están pensadas para
sistemas propios o con autorización de su dueño.

## Catálogo

| Skill | Depende de | Qué hace |
|---|---|---|
| [`ssllabs`](ssllabs/) | [SSL Labs API v4](https://github.com/ssllabs/ssllabs-scan) (Qualys) | Verifica el despliegue TLS/SSL de un dominio público: grado (A+ a F), protocolos obsoletos, vulnerabilidades conocidas (Heartbleed, POODLE, FREAK, ROBOT), Forward Secrecy, HSTS y vencimiento de certificado. Incluye script. |
| [`herramientas-seguridad`](herramientas-seguridad/) | gitleaks, semgrep, bandit, osv-scanner, cfn-lint, cfn-guard, syft | Dice cómo ejecutar cada escáner sin que imprima secretos, cómo filtrar falsos positivos y qué gate aplicar según el riesgo del proyecto. |
| [`seguridad-ia-agentes`](seguridad-ia-agentes/) | ninguna | Diseña o audita aplicaciones con modelos de IA, agentes, MCP, RAG y skills de terceros contra OWASP LLM Top 10, OWASP Agentic Top 10 y MITRE ATLAS; evalúa si es seguro instalar una skill, plugin, hook o servidor MCP externo. |
| [`ing-reversa`](ing-reversa/) | acceso de solo lectura al sistema; decompiladores según el stack (CFR, ILSpy, Ghidra) | Documenta un sistema interno heredado de la propia organización: código, configuraciones con secretos enmascarados, estructura de base de datos con muestras anonimizadas y mapa de integraciones. |

`herramientas-seguridad` asume los binarios instalados en `~/devsecops/bin`
dentro de WSL; ajusta la ruta y las versiones a tu instalación.

## Candidatas a sumar

Integraciones del mismo perfil que `ssllabs` (consulta a una API externa y
traduce el resultado a un hallazgo con severidad), no implementadas aún:

- **VirusTotal** - reputación de hashes, URLs, dominios e IPs.
- **URLScan.io** - análisis de URLs sospechosas.
- **Shodan** - exposición de servicios y puertos de un host o rango público.
- **HaveIBeenPwned** - verificación de dominios y correos en brechas conocidas.

El patrón a seguir es el de `ssllabs`: un `SKILL.md` con disparadores
explícitos en su `description`, un script en `scripts/` que resuelve la llamada
a la API (límite de tasa, paginación y reintentos) y una tabla de mapeo de la
señal de la API a severidad de hallazgo.

## Instalación

Como plugin de Claude Code, desde una sesión:

```
/plugin marketplace add matias00allende/claude-code-skills-toolkit
/plugin install security-skills@matias-allende
```

Instaladas así, las skills llevan el prefijo del plugin: `/security-skills:ssllabs`.

Por copia: cada skill es independiente. Copia la carpeta completa a tu directorio de
skills de Claude Code:

```bash
# Windows (Git Bash)
cp -r nombre-skill/ "$USERPROFILE/.claude/skills/nombre-skill/"

# macOS / Linux
cp -r nombre-skill/ "$HOME/.claude/skills/nombre-skill/"
```

## Autor

Matías Allende
[LinkedIn](https://www.linkedin.com/in/matiasallende/) · [GitHub](https://github.com/matias00allende)

## Licencia

MIT. Ver [LICENSE](LICENSE).
