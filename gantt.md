
<style>
.mermaid .tick > text {rotate: -45deg; text-anchor: end !important;}
</style>

```mermaid
%% Example with slection of syntaxes
gantt
dateFormat  YYYY-MM-DD
title Sample GANTT Chart

section Initialisation
cahier des charges: done, 2025-02-21, 2025-02-28
specification detaillée: active, 2025-02-21, 2025-02-28
conception: 2025-02-28, 2025-03-07
debut implementation: milestone, 2025-03-07,

section Implementation
collecte: 2025-03-07, 21d
aggregation data: 2025-03-28, 14d
visualisation: 2025-04-11, 2025-05-30
finalisation: 2025-05-30, 2025-06-06


rendu final: milestone, 2025-06-06,
presentation: milestone, 2025-06-13,

section documentation:
manuel utilisateur: 2025-05-23, 14d
manuel dev: 2025-05-23, 14d


```
