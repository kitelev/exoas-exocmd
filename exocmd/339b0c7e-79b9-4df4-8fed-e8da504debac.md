---
exo__Asset_uid: 339b0c7e-79b9-4df4-8fed-e8da504debac
exo__Asset_createdAt: 2026-12-01T10:48:07
exo__Asset_updatedAt: 2026-12-01T10:48:07
exo__Instance_class:
  - "[[db94101d-a4d9-40ca-8e9d-61a69246d7ff]]"
exo__Asset_createdBy: "[[b06d1ad4-6327-465d-9d6d-379d06f214d4]]"
exo__Asset_label: Allow idea-done (idea without ems status, ещё не «Исполнена» и не «В корзине»)
aliases:
  - Allow idea-done (idea without ems status, ещё не «Исполнена» и не «В корзине»)
exo__Asset_isDefinedBy: "[[60967c6a-4e8a-4ee3-8922-db98b981e4f4]]"
exocmd__Precondition_sparqlAsk: ASK { FILTER NOT EXISTS { $target <https://exocortex.my/ontology/exo#Instance_class> ?protoMarkerClass . ?protoMarkerClass <https://exocortex.my/ontology/exo#Class_superClass>* <https://exocortex.my/ontology/exo#Prototype> } $target <https://exocortex.my/ontology/exo#Instance_class> ?c . ?c <https://exocortex.my/ontology/exo#Class_superClass>* <https://exocortex.my/ontology/idea#Idea> . FILTER NOT EXISTS { $target <https://exocortex.my/ontology/ems#Effort_status> ?es } FILTER NOT EXISTS { $target <https://exocortex.my/ontology/flow#WorkItem_stage> ?stg . FILTER(!(?stg = <https://exocortex.my/ontology/flow#StageCapture> || CONTAINS(STR(?stg), "708f3d3d") || ?stg = <https://exocortex.my/ontology/flow#StageGrooming> || CONTAINS(STR(?stg), "588c65fc") || ?stg = <https://exocortex.my/ontology/flow#StageSanction> || CONTAINS(STR(?stg), "6ab0e123"))) } FILTER NOT EXISTS { $target <https://exocortex.my/ontology/idea#Idea_status> ?s . FILTER(?s = <https://exocortex.my/ontology/idea#IdeaStatusDone> || CONTAINS(STR(?s), "7cbec75d") || ?s = <https://exocortex.my/ontology/idea#IdeaStatusTrashed> || CONTAINS(STR(?s), "db9c8a31")) } }
---

Предусловие `idea-done`: ассет — идея по замыканию классов, статуса эффорта нет, статус идеи — не «Исполнена» и не «В корзине» (в том числе без статуса). Значения матчатся двумя формами (symbolic и подстрока uid).

Источник: RFC `2ac1f0d6-066f-49c8-a640-4c3c6e8d71f8` (v3), идея `5e778efa-03bf-4161-8011-f3146a453900`.

