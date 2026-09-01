# Relationships of 8gent-computer-releases

Family **face**: Sites and channels the outside world reaches. Story, docs, releases.

## Depends on

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| `8gent-computer` (Foundation, private) | build | distributes its built releases | product | active |

## Consumed by

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| none | | | | |

## Siblings in the same family

- `8gi-org` (Foundation, private): Private inner-circle portal: Next.js, Clerk, Convex, media and deck pages.
- `8gent-world` (Foundation, private): The ecosystem story at 8gent.world: docs portal, constitution mirror, decks and product pages. Hosts the kernel's static deck assets.
- `8gent-dev` (Foundation, private): Developer portal and docs for 8gent-code at 8gent.dev: install, package architecture, the triage bot.

## Neighbourhood graph

```mermaid
graph LR
  r_8gent_computer_releases["8gent-computer-releases"]
  r_8gent_computer["8gent-computer"]
  r_8gent_computer_releases --> r_8gent_computer
  style r_8gent_computer_releases stroke-width:3px
```

Text form of the same edges:

- 8gent-computer-releases depends on 8gent-computer (build): distributes its built releases
- 8gent-computer depends on 8gent-code (docs): shares the kernel specs and reference engines

