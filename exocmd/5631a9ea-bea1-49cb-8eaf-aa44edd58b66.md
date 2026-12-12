---
exo__Asset_uid: 5631a9ea-bea1-49cb-8eaf-aa44edd58b66
exo__Asset_createdAt: 2026-12-13T01:21:50
exo__Asset_updatedAt: 2026-12-13T01:21:50
exo__Instance_class:
  - "[[8619c4fc-64f1-4869-b17e-e34186cacca9]]"
exo__Asset_createdBy: "[[b06d1ad4-6327-465d-9d6d-379d06f214d4]]"
exo__Asset_label: exocmd__CommandPlacement
aliases:
  - exocmd__CommandPlacement
exo__Asset_isDefinedBy: "[[60967c6a-4e8a-4ee3-8922-db98b981e4f4]]"
exo__Class_superClass: "[[5ac2ff43-62b7-4316-af84-a731c3cadf7c]]"
exo__Class_description: "Размещение команды на поверхности: какие команды и в каком порядке показывать для класса цели на данной поверхности (мини-приложение, карточка в чате, Obsidian). RFC 8de6e96e v4."
---

# exocmd__CommandPlacement

- Реифицированная связь «команда → поверхность»: экземпляр говорит, что на поверхности `_surface` для ассетов класса `_targetClass` (по наследованию) показывается кнопка `_label` на месте `_order`; касание исполняет первую применимую команду из `_commands`.
- Отличие от `exocmd__CommandBinding`: биндинг привязывает команду к классу в Obsidian и задаёт место внутри одной поверхности (`_position`); размещение выбирает поверхность и короткий список. Решение фаундера 12–13.12.2026, RFC [[8de6e96e-cc3a-4e9c-ad71-7338c35078ce]].
- ⛔ Порядок `_commands` и `_undo` — порядок значений во frontmatter: граф порядок значений не хранит, читатель берёт список из файла.

