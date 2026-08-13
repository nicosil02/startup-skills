# startup-skills

Notas y setup para pasar de "no sé qué hacer" a "alguien me pagó", usando skills
ya hechas en vez de reinventarlas.

## Skills instaladas (de [wondelai/skills](https://github.com/wondelai/skills), MIT)

```bash
npx skills add wondelai/skills/mom-test --global
npx skills add wondelai/skills/hundred-million-offers --global
npx skills add wondelai/skills/create-business --global
```

| Skill | Para qué |
|---|---|
| `create-business` | metaskill: de idea a negocio validado, fase por fase, guarda estado en `docs/` |
| `mom-test` | preguntar a clientes sin que te mientan por cortesía |
| `hundred-million-offers` | diseñar la oferta y el precio (invocada también por `create-business`) |

## Uso

```
/create-business
```

Orquesta las otras dos (y varias más) en orden. Para invocar una sola suelta:

```
/mom-test
```

## Notas del proceso

Las notas de validación (entrevistas, ofertas probadas, resultados) van al
vault de Obsidian, no a este repo.

## Por qué no hay skills propias aquí

Existían dos skills caseras (`elegir-idea`, `validar-rapido`) que hacían lo
mismo que `create-business` + `mom-test`, pero peor probadas. Se borraron para
no mantener una versión inferior de algo que ya existe.
