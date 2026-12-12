---
exo__Asset_uid: a25b1ecf-da1a-4b07-bbbb-311f1a27c54e
exo__Asset_createdAt: 2026-12-13T01:30:53
exo__Asset_updatedAt: 2026-12-13T01:30:53
exo__Instance_class:
  - "[[db94101d-a4d9-40ca-8e9d-61a69246d7ff]]"
exo__Asset_createdBy: "[[b06d1ad4-6327-465d-9d6d-379d06f214d4]]"
exo__Asset_label: "Allow idea-exoize-now (идея эхоизации: «Новая», «Отложена» или «В работе» без requestedNow)"
aliases:
  - "Allow idea-exoize-now (идея эхоизации: «Новая», «Отложена» или «В работе» без requestedNow)"
exo__Asset_isDefinedBy: "[[60967c6a-4e8a-4ee3-8922-db98b981e4f4]]"
exocmd__Precondition_sparqlAsk: ASK { FILTER NOT EXISTS { $target <https://exocortex.my/ontology/exo#Instance_class> ?protoMarkerClass . ?protoMarkerClass <https://exocortex.my/ontology/exo#Class_superClass>* <https://exocortex.my/ontology/exo#Prototype> } $target <https://exocortex.my/ontology/exo#Instance_class> ?c . FILTER(?c = <https://exocortex.my/ontology/exoization-ideas#ExoizationIdea> || CONTAINS(STR(?c), "bc8d7c4f")) FILTER NOT EXISTS { $target <https://exocortex.my/ontology/ems#Effort_status> ?es } FILTER NOT EXISTS { $target <https://exocortex.my/ontology/idea#Idea_status> ?s . FILTER(?s = <https://exocortex.my/ontology/idea#IdeaStatusTrashed> || CONTAINS(STR(?s), "db9c8a31") || ?s = <https://exocortex.my/ontology/idea#IdeaStatusDone> || CONTAINS(STR(?s), "7cbec75d")) } FILTER NOT EXISTS { $target <https://exocortex.my/ontology/idea#Idea_status> ?d . FILTER(?d = <https://exocortex.my/ontology/idea#IdeaStatusDoing> || CONTAINS(STR(?d), "c8cd0e1c")) $target <https://exocortex.my/ontology/exoization-ideas#ExoizationIdea_requestedNow> ?r } }
---

Предусловие команды «Idea — Exoize Now» (`idea-exoize-now`): `true`, когда
1. ассет — идея эхоизации (`exoization-ideas__ExoizationIdea`, обе формы IRI) и не прототип;
2. у ассета нет `ems__Effort_status`;
3. статус — «Новая», «Отложена», без статуса либо «В работе» БЕЗ `requestedNow`: «В работе» с `requestedNow` уже взята исполнителем, «Исполнена» — только через `idea-reopen`, «В корзине» — скрыта.

Значения статуса матчатся двумя формами (symbolic `idea#…` и подстрока UID) — dual-IRI.

Источник: RFC `d75c0d5a-f5dd-4e1b-bb88-6d040c90142b` §1, Ф0 проекта `23ea52f2`.

