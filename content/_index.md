---
# Keeps the photos beside every page private: only their resized copies are
# published. A site with a content/_index.md of its own needs the same setting in
# its hugo.toml, as in exampleSite/hugo.toml.
build:
  publishResources: false
cascade:
  build:
    publishResources: false
---
