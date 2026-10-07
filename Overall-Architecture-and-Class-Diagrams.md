Show us the layers in your system and your domain classes. You can also include individual class diagrams in your stories on GitHub
Put in your highlevel arch diagram (ie the major components)

For all existing arch diagrams, please only describe changes in your arch

# System Architecture

<img width="477" height="1029" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/97f64455-07e7-40e7-ba01-fb71a9c3890f" />

## Overview

The system is a three-layer web application: a **React + TypeScript** frontend, a **FastAPI** backend built as a **modular monolith**, and a **PostgreSQL** database. The backend is deployed as one application but organized into domain modules with enforced boundaries, so it can be developed and reasoned about one module at a time.

## Layers

**Frontend (React + TypeScript).** The single-page app users interact with. It talks to the backend over its API.

**Backend (FastAPI, modular monolith).** All business logic lives here, split into the modules described below.

**Database (PostgreSQL).** Stores core application data and supports search.

## Dependency rule

Modules are arranged in tiers. The diagram reads top to bottom, and **a module may only import from tiers below it**. Modules in the same tier do not depend on each other. This keeps dependencies flowing in one direction, prevents circular imports, and means changes to a lower-tier module are the only ones that can affect modules above it.

## Modules

### Tier 5: Discovery and delivery
| Module | Responsibility |
|---|---|
| **Explore** | Search and ranking of content. |
| **Feed** | Builds and serves feed entries (`feed_entries`). |
| **Notifications** | Creates and delivers notifications about activity. |

### Tier 4: Content support and safety
| Module | Responsibility |
|---|---|
| **Knowledge** | Documentation and FAQ content. |
| **Moderation** | User reports and takedowns. |

### Tier 3: Social
| Module | Responsibility |
|---|---|
| **Social** | Follows, bookmarks, and folders. Bookmarks and folders apply to projects, so this module depends on Projects directly. |

### Tier 2: Projects
The largest module, organized into sub-modules for the concrete content types:

| Sub-module | Responsibility |
|---|---|
| **Project** | The project entity and its lifecycle. |
| **Updates** | Updates posted to a project. |
| **Tutorials** | Tutorial content. |

### Tier 1b: FeedItems
| Sub-module | Responsibility |
|---|---|
| **FeedItem** | The shared base for all user-created content. Holds logic common to every feed item, such as ownership and visibility. |
| **Comments** | Comments on feed items. |

FeedItem is its own module rather than part of Projects because several modules need it without caring about the concrete type: users create feed items (Accounts), notifications are about them (Notifications), people report them (Moderation), and feed entries point to them (Feed). Making them depend on a small, stable module avoids coupling them to all of Projects.

### Tier 1a: Foundation
| Module | Responsibility |
|---|---|
| **Accounts** | Users and profiles. |
| **Media** | File assets and uploads. |
