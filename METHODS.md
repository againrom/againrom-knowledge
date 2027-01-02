# Claim method index

Each claim ID in the ledgers carries one label for how its finding was acquired. The label is computed from the claim text and the claims that share its experiments. It is not a confidence grade.

- **observation.** The claim's own row and card cite no code location. The finding comes from runtime observation or from reading installed files.
- **static analysis.** The claim's own row or card cites a code location: a routine name, an address inside a game executable, or a partial address pattern. An address counts in any written form: a long hex number, a six- or seven-digit hex number that lies in an executable section and has address context (a hex letter, a tool query, a file path or a neighbouring address), or the little-endian bytes of one. The finding rests at least in part on reading the executable's code.
- **mixed.** The claim cites no code location itself, but an experiment cited in its Evidence also produced a claim that does. Observation and code reading were both applied to the same question.

Retracted claims keep their label and show their ledger status.

Claims labelled: 9227. Observation: 99. Static analysis: 8246. Mixed: 882.

## Ledger ai

| ID | Method | Status |
|---|---|---|
| AI-1046 | static analysis | ● active (amended) |
| AI-1047 | static analysis | ● active (amended) |
| AI-1048 | static analysis | ● active (amended) |
| AI-1049 | static analysis | ● active |
| AI-1050 | static analysis | ● active |
| AI-1017 | static analysis | ● active (amended) |
| AI-1018 | static analysis | ● active |
| AI-1019 | static analysis | ● active (amended) |
| AI-997 | static analysis | ● active |
| AI-998 | static analysis | ● active |
| AI-999 | static analysis | ● active |
| AI-1000 | static analysis | ● active |
| AI-1001 | static analysis | ● active |
| AI-982 | static analysis | ● active |
| AI-983 | static analysis | ● active (amended) |
| AI-984 | static analysis | ● active |
| AI-882 | static analysis | ● active (amended) |
| AI-883 | static analysis | ● active (amended) |
| AI-884 | static analysis | ● active |
| AI-885 | static analysis | ● active |
| AI-886 | static analysis | ● active |
| AI-887 | static analysis | ● active (partially retracted) |
| AI-888 | static analysis | ● active |
| AI-889 | static analysis | ● active |
| AI-890 | static analysis | ● active |
| AI-891 | static analysis | ● active (amended) |
| AI-902 | mixed | ● active |
| AI-903 | static analysis | ● active (amended) |
| AI-904 | static analysis | ● active |
| AI-905 | static analysis | ● active (amended) |
| AI-906 | static analysis | ● active (amended) |
| AI-907 | static analysis | ● active (amended) |
| AI-908 | static analysis | ● active |
| AI-909 | static analysis | ● active |
| AI-910 | static analysis | ● active (amended) |
| AI-911 | static analysis | ● active |
| AI-912 | static analysis | ● active |
| AI-913 | static analysis | ● active (amended) |
| AI-862 | static analysis | ● active |
| AI-863 | static analysis | ● active (amended) |
| AI-864 | static analysis | ● active (amended) |
| AI-865 | static analysis | ● active |
| AI-866 | static analysis | ● active (amended) |
| AI-867 | static analysis | ● active (amended) |
| AI-868 | static analysis | ● active |
| AI-869 | static analysis | ● active |
| AI-870 | static analysis | ● active (amended) |
| AI-871 | static analysis | ● active (amended) |
| AI-872 | static analysis | ● active |
| AI-826 | static analysis | ● active (amended) |
| AI-827 | static analysis | ● active |
| AI-828 | static analysis | ● active (amended) |
| AI-829 | static analysis | ● active (amended) |
| AI-830 | static analysis | ● active |
| AI-831 | static analysis | ● active |
| AI-832 | static analysis | ✔ promoted (amended) |
| AI-833 | mixed | ● active |
| AI-834 | static analysis | ● active |
| AI-810 | static analysis | ● active |
| AI-811 | static analysis | ● active |
| AI-812 | static analysis | ● active (amended) |
| AI-813 | static analysis | ● active |
| AI-814 | static analysis | ● active (amended) |
| AI-815 | static analysis | ● active (amended) |
| AI-816 | static analysis | ● active (amended) |
| AI-354 | static analysis | ● active (amended) |
| AI-355 | static analysis | ● active |
| AI-356 | static analysis | ● active |
| AI-357 | static analysis | ● active |
| AI-349 | static analysis | ● active (amended) |
| AI-350 | static analysis | ● active (amended) |
| AI-351 | static analysis | ● active (amended) |
| AI-352 | static analysis | ● active (amended, partially retracted) |
| AI-353 | static analysis | ● active |
| AI-ACTIVITY-324 | static analysis | ✔ promoted (amended) |
| AI-FORMOWNER-314 | static analysis | ✔ promoted (amended) |
| AI-FORMCMD-315 | static analysis | ✔ promoted |
| AI-FORMTRIGGER-316 | static analysis | ✔ promoted (amended) |
| AI-FORMACTIVE-317 | static analysis | ✔ promoted (amended) |
| AI-STRUCTUSE-306 | static analysis | ✔ promoted (amended) |
| AI-SPELLIDENT-286 | static analysis | ✔ promoted |
| AI-SPELLPOP-287 | static analysis | ✔ promoted |
| AI-SPELLCAP-288 | static analysis | ✔ promoted |
| AI-SPELLGUARD-289 | static analysis | ✔ promoted |
| AI-SPELLITEM-290 | static analysis | ✔ promoted |
| AI-QUICKASSIGN-278 | static analysis | ● active |
| AI-QUICKINVOKE-279 | static analysis | ● active (amended) |
| AI-QUICKOWNER-280 | static analysis | ● active |
| AI-QUICKSAVE-281 | static analysis | ● active (amended) |
| AI-1282 | static analysis | ● active (branch candidate) |
| AI-1283 | static analysis | ● active (amended, branch candidate) |
| AI-1284 | static analysis | ● active (branch candidate, amended) |
| AI-1286 | static analysis | ● active (branch candidate) |
| AI-1287 | static analysis | ● active (branch candidate) |
| AI-RETREAT-270 | static analysis | ● active |
| AI-RETREAT-271 | static analysis | ● active |
| AI-RETREAT-272 | static analysis | ● active |
| AI-RETREAT-273 | static analysis | ● active (amended) |
| AI-RETREAT-274 | static analysis | ● active (amended) |
| AI-RETREAT-275 | static analysis | ● active |
| AI-SPRAY-266 | static analysis | ● active (amended) |
| AI-SPRAY-267 | static analysis | ● active (amended) |
| AI-INPUT-121 | static analysis | ● active (amended) |
| AI-SELECT-122 | mixed | ● active |
| AI-PANEL-123 | static analysis | ● active |
| AI-MINIMAP-124 | mixed | ● active |
| AI-KEY-125 | static analysis | ● active (amended) |
| AI-CURSOR-126 | static analysis | ● active |
| AI-INPUT-127 | mixed | ● active |
| AI-FILTER-001 | static analysis | ● active (amended) |
| AI-ACQUIRE-002 | static analysis | ● active |
| AI-LIST-003 | static analysis | ● active (amended) |
| AI-DIPLO-004 | static analysis | ● active (amended, superseded) |
| AI-DIPLO-005 | static analysis | ● active |
| AI-SIGHT-006 | static analysis | ● active (amended, partially retracted, superseded, contested) |
| AI-GUARD-007 | static analysis | ● active (amended) |
| AI-TICK-008 | static analysis | ● active (contested, amended) |
| AI-GROUP-009 | static analysis | ● active (superseded) |
| AI-ORDER-010 | static analysis | ● active |
| AI-STATE-011 | static analysis | ● active (amended, superseded) |
| AI-GUARD-012 | static analysis | ● active (amended, partially retracted, superseded) |
| AI-PATROL-013 | static analysis | ● active (partially retracted) |
| AI-RADIUS-014 | static analysis | ● active (amended, superseded, contested) |
| AI-AUTHOR-015 | static analysis | ● active (amended, superseded) |
| AI-DIFF-016 | static analysis | ● active |
| AI-PATROL-017 | static analysis | ● active |
| AI-PATROL-018 | static analysis | ● active |
| AI-PATROL-019 | static analysis | ● active |
| AI-GROUPCMD-020 | static analysis | ● active (amended, superseded) |
| AI-GUARD-021 | static analysis | ● active (amended) |
| AI-SWARM-022 | static analysis | ● active (amended) |
| AI-MOVE-023 | static analysis | ● active (superseded, amended) |
| AI-SWARM2-024 | static analysis | ● active (amended, superseded) |
| AI-ROAM-025 | static analysis | ● active (amended) |
| AI-WITHDRAW-026 | static analysis | ● active |
| AI-WITHDRAW-027 | static analysis | ● active (amended) |
| AI-WITHDRAW-028 | static analysis | ● active (amended, partially retracted) |
| AI-CLASS-029 | static analysis | ● active |
| AI-CLASS-030 | static analysis | ● active (amended) |
| AI-ORDER-031 | static analysis | ● active (amended) |
| AI-CMD-032 | static analysis | ● active |
| AI-CMD-033 | static analysis | ● active (amended) |
| AI-PROGRESS-034 | static analysis | ● active (amended, superseded) |
| AI-DEAD-035 | static analysis | ● active |
| AI-DEAD-036 | static analysis | ● active |
| AI-FORM-037 | static analysis | ● active (amended, partially retracted) |
| AI-SPREAD-038 | static analysis | ● active |
| AI-ORDER-039 | static analysis | ● active (amended, partially retracted) |
| AI-PURSUE-040 | static analysis | ● active |
| AI-BREAK-041 | static analysis | ● active |
| AI-POST-042 | static analysis | ● active (amended, partially retracted, superseded) |
| AI-STATE-043 | static analysis | ● active (amended) |
| AI-THREAT-044 | static analysis | ● active (amended, superseded) |
| AI-ROUTE-045 | static analysis | ● active (amended) |
| AI-CENSUS-046 | mixed | ● active |
| AI-CENSUS-047 | static analysis | ● active |
| AI-CENSUS-048 | mixed | ● active |
| AI-ROOT-049 | mixed | ● active |
| AI-CLICK-050 | static analysis | ● active (partially retracted, amended) |
| AI-CLICK-051 | static analysis | ● active (amended, superseded) |
| AI-CURSOR-052 | static analysis | ● active (amended, partially retracted) |
| AI-PANEL-053 | static analysis | ● active (partially retracted, superseded) |
| AI-CMD-054 | static analysis | ● active |
| AI-STRIKE-055 | static analysis | ● active |
| AI-RETAL-056 | static analysis | ● active (amended) |
| AI-ARBITER-057 | static analysis | ● active |
| AI-RAND-058 | static analysis | ● active (amended, superseded) |
| AI-KEYMOD-059 | static analysis | ● active (amended) |
| AI-PANEL-060 | static analysis | ● active |
| AI-PANEL-061 | static analysis | ● active (partially retracted) |
| AI-MINIMAP-062 | static analysis | ● active (amended) |
| AI-SURFACE-063 | static analysis | ● active (partially retracted, superseded) |
| AI-FANOUT-064 | static analysis | ● active (amended) |
| AI-SELECT-065 | static analysis | ● active (amended) |
| AI-FACE-066 | static analysis | ● active (amended) |
| AI-FACE-067 | static analysis | ● active (amended) |
| AI-GROUPSEE-068 | static analysis | ● active (amended) |
| AI-SCORE-069 | static analysis | ● active |
| AI-PREF-070 | static analysis | ● active |
| AI-COST-071 | static analysis | ● active (amended) |
| AI-REACH-072 | static analysis | ● active (amended) |
| AI-327 | static analysis | ● active |
| AI-328 | static analysis | ● active |
| AI-329 | static analysis | ● active |
| AI-FLIER-073 | static analysis | ● active |
| AI-GRPGUARD-074 | static analysis | ● active (amended, partially retracted) |
| AI-RADFREEZE-075 | static analysis | ● active (amended, partially retracted) |
| AI-STAND-076 | static analysis | ● active (amended) |
| AI-REISSUE-077 | static analysis | ● active |
| AI-DEADROLL-078 | static analysis | ● active |
| AI-GATE-079 | static analysis | ● active (amended, partially retracted) |
| AI-CLOCK-080 | static analysis | ● active |
| AI-LOS-081 | static analysis | ● active |
| AI-DIPLO-082 | static analysis | ● active (amended) |
| AI-DIPLO-083 | static analysis | ● active (partially retracted) |
| AI-DIPLO-084 | static analysis | ● active |
| AI-DIPLO-085 | static analysis | ● active |
| AI-DIPLO-086 | static analysis | ● active |
| AI-LOS-087 | static analysis | ● active |
| AI-LOS-088 | static analysis | ● active |
| AI-LOS-089 | static analysis | ● active |
| AI-LOS-090 | static analysis | ● active |
| AI-LOS-091 | static analysis | ● active |
| AI-SIGHT-092 | static analysis | ● active (partially retracted) |
| AI-SIGHT-093 | static analysis | ● active |
| AI-SIGHT-094 | static analysis | ● active |
| AI-POST-095 | static analysis | ● active |
| AI-POST-096 | static analysis | ● active |
| AI-POST-097 | static analysis | ● active |
| AI-STANCE-098 | static analysis | ● active (amended) |
| AI-LOAD-099 | static analysis | ● active |
| AI-GATE-100 | static analysis | ● active |
| AI-CENTRE-101 | static analysis | ● active |
| AI-RANGE-102 | static analysis | ● active |
| AI-JITTER-103 | static analysis | ● active |
| AI-TURN-104 | static analysis | ● active |
| AI-CANDCOUNT-105 | static analysis | ● active |
| AI-CANDLIST-106 | static analysis | ● active |
| AI-SWARM2GATE-107 | static analysis | ● active |
| AI-CMDSET45-108 | static analysis | ● active |
| AI-BB4SWEEP-109 | static analysis | ● active |
| AI-CANDBYTE-110 | static analysis | ● active |
| AI-DEFEND-111 | static analysis | ● active (amended) |
| AI-FOLLOW-112 | static analysis | ● active |
| AI-FOLLOWTAB-113 | static analysis | ● active |
| AI-FOLLOWGAP-114 | static analysis | ● active |
| AI-FOLLOWRANGE-115 | static analysis | ● active |
| AI-FOLLOWSET-116 | static analysis | ● active |
| AI-FOLLOWAUTH-117 | static analysis | ● active |
| AI-FOLLOWHEAL-118 | static analysis | ● active (amended) |
| AI-FOLLOWDEATH-119 | static analysis | ● active (partially retracted) |
| AI-SCRIPTATTACK-120 | static analysis | ● active (amended, superseded) |
| AI-MINIMAP-156 | static analysis | ● active (amended, partially retracted) |
| AI-MINIMAP-157 | static analysis | ● active |
| AI-PANEL-158 | static analysis | ● active (amended) |
| AI-CURSOR-172 | static analysis | ● active (amended, partially retracted) |
| AI-CURSOR-173 | static analysis | ● active |
| AI-CURSOR-174 | static analysis | ● active |
| AI-CURSOR-175 | static analysis | ● active (amended) |
| AI-CURSOR-176 | static analysis | ● active (amended) |
| AI-CURSOR-177 | static analysis | ● active |
| AI-CURSOR-178 | static analysis | ● active (amended) |
| AI-CURSOR-188 | static analysis | ● active |
| AI-CURSOR-189 | static analysis | ● active |
| AI-CURSOR-190 | static analysis | ● active (amended) |
| AI-CURSOR-191 | static analysis | ● active |
| AI-CURSOR-192 | static analysis | ● active |
| AI-CURSOR-193 | static analysis | ● active |
| AI-CURSOR-194 | static analysis | ● active |
| AI-CURSOR-195 | static analysis | ● active |
| AI-CURSOR-196 | static analysis | ● active |
| AI-CURSOR-202 | static analysis | ● active |
| AI-CURSOR-203 | static analysis | ● active |
| AI-CURSOR-204 | static analysis | ● active |
| AI-CURSOR-205 | static analysis | ● active |
| AI-CURSOR-206 | static analysis | ● active (amended) |
| AI-CURSOR-207 | static analysis | ● active |
| AI-CURSOR-208 | static analysis | ● active |
| AI-CURSOR-209 | static analysis | ● active (amended) |
| AI-CURSOR-218 | static analysis | ● active |
| AI-CURSOR-219 | static analysis | ● active |
| AI-CURSOR-220 | static analysis | ● active |
| AI-CURSOR-221 | static analysis | ● active |
| AI-CURSOR-222 | static analysis | ● active |
| AI-CURSOR-223 | static analysis | ● active (amended) |
| AI-CURSOR-224 | static analysis | ● active |
| AI-CURSOR-225 | static analysis | ● active |
| AI-CURSOR-226 | static analysis | ● active |
| AI-CURSOR-227 | static analysis | ● active |
| AI-CURSOR-228 | static analysis | ● active |
| AI-CURSOR-229 | static analysis | ● active (amended) |
| AI-CURSOR-230 | static analysis | ● active (amended) |
| AI-CURSOR-231 | static analysis | ● active (amended) |
| AI-CURSOR-232 | static analysis | ● active |
| AI-CURSOR-233 | static analysis | ● active (amended, partially retracted) |
| AI-CURSOR-234 | static analysis | ● active (amended, partially retracted) |
| AI-CURSOR-235 | static analysis | ● active |
| AI-CURSOR-236 | static analysis | ● active |
| AI-CURSOR-242 | static analysis | ● active |
| AI-CURSOR-243 | static analysis | ● active |
| AI-ORDER-294 | static analysis | ● active |
| AI-332 | static analysis | ● active (amended) |
| AI-335 | static analysis | ● active (amended) |
| AI-336 | static analysis | ● active |
| AI-337 | static analysis | ● active |
| AI-340 | static analysis | ● active |
| AI-341 | static analysis | ● active (amended, partially retracted) |
| AI-360 | static analysis | ● active (amended) |
| AI-361 | static analysis | ● active (amended) |
| AI-362 | static analysis | ● active |
| AI-363 | static analysis | ● active |
| AI-364 | static analysis | ● active |
| AI-365 | static analysis | ● active (amended) |
| AI-366 | static analysis | ● active (amended) |
| AI-367 | static analysis | ● active |
| AI-370 | static analysis | ● active (amended) |
| AI-371 | static analysis | ● active (amended) |
| AI-372 | static analysis | ● active (amended) |
| AI-373 | static analysis | ● active (amended) |
| AI-374 | static analysis | ● active (amended) |
| AI-375 | static analysis | ● active (amended) |
| AI-394 | static analysis | ● active (amended) |
| AI-395 | static analysis | ● active |
| AI-376 | static analysis | ✔ promoted (amended) |
| AI-377 | static analysis | ✔ promoted (amended) |
| AI-378 | static analysis | ● active (amended) |
| AI-381 | static analysis | ● active (amended) |
| AI-382 | static analysis | ● active (amended) |
| AI-383 | static analysis | ● active (amended) |
| AI-384 | static analysis | ● active (amended) |
| AI-385 | static analysis | ● active (amended) |
| AI-387 | static analysis | ● active |
| AI-390 | static analysis | ● active |
| AI-391 | static analysis | ● active |
| AI-392 | static analysis | ● active |
| AI-393 | mixed | ● active |
| AI-397 | static analysis | ✔ promoted (branch candidate) |
| AI-398 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-405 | static analysis | ● active (amended, partially retracted) |
| AI-406 | static analysis | ● active |
| AI-407 | static analysis | ● active |
| AI-408 | static analysis | ● active |
| AI-409 | static analysis | ● active |
| AI-410 | static analysis | ● active |
| AI-411 | static analysis | ● active (amended) |
| AI-412 | static analysis | ● active (partially retracted) |
| AI-413 | static analysis | ● active (amended) |
| AI-414 | static analysis | ● active |
| AI-415 | static analysis | ● active (amended) |
| AI-416 | static analysis | ● active |
| AI-417 | static analysis | ● active |
| AI-418 | static analysis | ● active |
| AI-437 | static analysis | ● active |
| AI-438 | static analysis | ● active (amended) |
| AI-443 | static analysis | ✔ promoted (amended) |
| AI-444 | static analysis | ✔ promoted |
| AI-445 | static analysis | ✔ promoted (amended) |
| AI-446 | static analysis | ✔ promoted |
| AI-447 | static analysis | ✔ promoted |
| AI-449 | static analysis | ✔ promoted (superseded) |
| AI-450 | static analysis | ✔ promoted |
| AI-451 | static analysis | ✔ promoted (amended) |
| AI-452 | static analysis | ✔ promoted |
| AI-453 | static analysis | ✔ promoted |
| AI-454 | static analysis | ✔ promoted |
| AI-455 | static analysis | ✔ promoted |
| AI-456 | static analysis | ✔ promoted |
| AI-457 | static analysis | ✔ promoted |
| AI-458 | static analysis | ✔ promoted |
| AI-459 | static analysis | ✔ promoted |
| AI-460 | static analysis | ✔ promoted |
| AI-461 | static analysis | ✔ promoted |
| AI-462 | static analysis | ✔ promoted |
| AI-463 | static analysis | ✔ promoted |
| AI-464 | static analysis | ✔ promoted |
| AI-469 | static analysis | ● active (branch candidate) |
| AI-470 | static analysis | ● active (branch candidate) |
| AI-471 | static analysis | ● active (branch candidate) |
| AI-474 | static analysis | ● active (amended, branch candidate) |
| AI-475 | mixed | ✔ promoted (branch candidate) |
| AI-476 | static analysis | ✔ promoted (branch candidate) |
| AI-477 | static analysis | ✔ promoted (branch candidate) |
| AI-478 | static analysis | ✔ promoted (branch candidate) |
| AI-842 | static analysis | ● active (amended) |
| AI-843 | static analysis | ● active |
| AI-844 | static analysis | ● active (amended) |
| AI-845 | static analysis | ● active |
| AI-846 | static analysis | ● active |
| AI-847 | static analysis | ● active (amended) |
| AI-848 | static analysis | ● active (amended) |
| AI-849 | static analysis | ● active |
| AI-850 | static analysis | ● active |
| AI-851 | static analysis | ● active (amended) |
| AI-852 | static analysis | ● active |
| AI-479 | static analysis | ● active (amended) |
| AI-487 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-488 | static analysis | ✔ promoted (branch candidate) |
| AI-489 | static analysis | ✔ promoted (branch candidate) |
| AI-490 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-491 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-499 | static analysis | ✔ promoted (branch candidate, amended, partially retracted) |
| AI-500 | static analysis | ✔ promoted (branch candidate) |
| AI-501 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-502 | static analysis | ✔ promoted (branch candidate) |
| AI-503 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-509 | static analysis | ✔ promoted (branch candidate) |
| AI-510 | static analysis | ✔ promoted (branch candidate) |
| AI-511 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-512 | static analysis | ✔ promoted (branch candidate) |
| AI-513 | static analysis | ✔ promoted (branch candidate) |
| AI-514 | static analysis | ✔ promoted (branch candidate) |
| AI-515 | static analysis | ✔ promoted (branch candidate) |
| AI-516 | static analysis | ✔ promoted (branch candidate) |
| AI-527 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-528 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-529 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-530 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-531 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-532 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-533 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-534 | static analysis | ✔ promoted (branch candidate) |
| AI-535 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-553 | static analysis | ✔ promoted (branch candidate) |
| AI-554 | static analysis | ✔ promoted (branch candidate) |
| AI-555 | static analysis | ✔ promoted (branch candidate) |
| AI-556 | static analysis | ✔ promoted (branch candidate) |
| AI-557 | static analysis | ✔ promoted (branch candidate) |
| AI-558 | static analysis | ✔ promoted (branch candidate) |
| AI-559 | static analysis | ✔ promoted (branch candidate) |
| AI-560 | static analysis | ✔ promoted (branch candidate) |
| AI-561 | static analysis | ✔ promoted (amended, branch candidate) |
| AI-562 | static analysis | ✔ promoted (branch candidate) |
| AI-563 | static analysis | ✔ promoted (branch candidate) |
| AI-567 | static analysis | ● active |
| AI-568 | static analysis | ● active (partially retracted) |
| AI-569 | static analysis | ● active |
| AI-570 | static analysis | ● active (amended) |
| AI-571 | static analysis | ● active |
| AI-572 | static analysis | ● active |
| AI-573 | static analysis | ● active |
| AI-574 | static analysis | ● active (amended) |
| AI-585 | static analysis | ● active |
| AI-586 | static analysis | ● active (amended) |
| AI-587 | static analysis | ● active |
| AI-588 | static analysis | ● active |
| AI-589 | static analysis | ● active (amended) |
| AI-597 | static analysis | ● active |
| AI-598 | static analysis | ● active |
| AI-599 | static analysis | ● active |
| AI-600 | static analysis | ● active |
| AI-609 | static analysis | ● active (amended) |
| AI-610 | static analysis | ● active (amended) |
| AI-611 | static analysis | ● active (amended) |
| AI-617 | static analysis | ● active (amended) |
| AI-618 | static analysis | ● active (amended) |
| AI-619 | static analysis | ● active (amended) |
| AI-620 | static analysis | ● active (amended) |
| AI-517 | static analysis | ● active (amended) |
| AI-518 | static analysis | ● active (amended) |
| AI-519 | static analysis | ● active (amended) |
| AI-520 | static analysis | ● active (amended) |
| AI-521 | static analysis | ● active |
| AI-522 | static analysis | ● active (amended) |
| AI-523 | static analysis | ● active (amended) |
| AI-524 | static analysis | ● active (amended) |
| AI-525 | static analysis | ● active |
| AI-526 | static analysis | ● active (amended) |
| AI-541 | static analysis | ● active |
| AI-542 | static analysis | ● active |
| AI-543 | static analysis | ● active |
| AI-544 | static analysis | ● active |
| AI-545 | static analysis | ● active |
| AI-546 | static analysis | ● active (amended) |
| AI-547 | static analysis | ● active |
| AI-548 | static analysis | ● active (amended) |
| AI-549 | static analysis | ● active |
| AI-550 | static analysis | ● active |
| AI-SCRIPTGUARD-625 | static analysis | ● active |
| AI-628 | static analysis | ● active |
| AI-629 | static analysis | ● active |
| AI-630 | static analysis | ● active |
| AI-632 | static analysis | ● active |
| AI-633 | static analysis | ● active (amended) |
| AI-634 | static analysis | ● active (amended) |
| AI-635 | static analysis | ● active (amended) |
| AI-636 | static analysis | ✔ promoted (amended) |
| AI-637 | static analysis | ● active (amended) |
| AI-638 | static analysis | ● active |
| AI-639 | static analysis | ● active |
| AI-640 | static analysis | ● active |
| AI-641 | static analysis | ● active (amended) |
| AI-642 | static analysis | ● active (amended) |
| AI-643 | static analysis | ● active |
| AI-644 | static analysis | ● active |
| AI-645 | static analysis | ● active (partially retracted, amended) |
| AI-646 | static analysis | ● active (amended) |
| AI-648 | static analysis | ● active |
| AI-649 | static analysis | ● active (superseded) |
| AI-650 | static analysis | ● active (amended) |
| AI-651 | static analysis | ● active |
| AI-652 | static analysis | ● active (amended) |
| AI-653 | static analysis | ● active (amended) |
| AI-654 | static analysis | ● active (amended) |
| AI-658 | static analysis | ● active |
| AI-659 | static analysis | ● active |
| AI-660 | static analysis | ● active |
| AI-661 | static analysis | ● active (amended) |
| AI-662 | static analysis | ● active |
| AI-484 | static analysis | ✔ promoted (amended) |
| AI-485 | static analysis | ✔ promoted |
| AI-666 | static analysis | ✔ promoted (branch candidate) |
| AI-667 | static analysis | ✔ promoted (branch candidate) |
| AI-672 | static analysis | ● active |
| AI-673 | static analysis | ● active |
| AI-674 | static analysis | ● active (amended) |
| AI-675 | static analysis | ● active (amended) |
| AI-678 | static analysis | ✔ promoted (branch candidate) |
| AI-682 | static analysis | ● active (branch candidate) |
| AI-683 | static analysis | ● active (branch candidate) |
| AI-684 | static analysis | ● active (branch candidate) |
| AI-685 | static analysis | ● active (branch candidate) |
| AI-686 | static analysis | ● active (branch candidate) |
| AI-690 | static analysis | ✔ promoted (branch candidate) |
| AI-691 | static analysis | ✔ promoted (branch candidate) |
| AI-692 | static analysis | ✔ promoted (branch candidate) |
| AI-693 | static analysis | ✔ promoted (branch candidate) |
| AI-694 | static analysis | ✔ promoted (branch candidate) |
| AI-695 | static analysis | ● active (branch candidate) |
| AI-696 | static analysis | ✔ promoted (branch candidate) |
| AI-697 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-698 | static analysis | ✔ promoted (branch candidate) |
| AI-699 | static analysis | ✔ promoted (amended, branch candidate) |
| AI-700 | static analysis | ✔ promoted (branch candidate) |
| AI-701 | static analysis | ✔ promoted (branch candidate) |
| AI-702 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-703 | static analysis | ✔ promoted (branch candidate) |
| AI-704 | static analysis | ✔ promoted (branch candidate) |
| AI-705 | static analysis | ✔ promoted (branch candidate) |
| AI-706 | static analysis | ✔ promoted (branch candidate) |
| AI-707 | static analysis | ✔ promoted (branch candidate) |
| AI-708 | static analysis | ✔ promoted (branch candidate) |
| AI-709 | static analysis | ✔ promoted (branch candidate) |
| AI-710 | static analysis | ✔ promoted (branch candidate) |
| AI-714 | static analysis | ✔ promoted (branch candidate) |
| AI-715 | static analysis | ✔ promoted (branch candidate) |
| AI-716 | static analysis | ✔ promoted (branch candidate) |
| AI-717 | static analysis | ✔ promoted (branch candidate) |
| AI-718 | static analysis | ✔ promoted (branch candidate) |
| AI-719 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-720 | static analysis | ✔ promoted (branch candidate) |
| AI-721 | static analysis | ✔ promoted (branch candidate) |
| AI-722 | static analysis | ✔ promoted (branch candidate) |
| AI-738 | static analysis | ✔ promoted (branch candidate) |
| AI-739 | static analysis | ✔ promoted (branch candidate) |
| AI-740 | static analysis | ✔ promoted (branch candidate) |
| AI-741 | static analysis | ✔ promoted (branch candidate) |
| AI-742 | static analysis | ✔ promoted (branch candidate) |
| AI-743 | static analysis | ✔ promoted (branch candidate, amended) |
| AI-744 | mixed | ✔ promoted (branch candidate) |
| AI-745 | static analysis | ✔ promoted (branch candidate) |
| AI-750 | mixed | ✔ promoted (branch candidate) |
| AI-751 | mixed | ✔ promoted (branch candidate) |
| AI-752 | mixed | ✔ promoted (amended, branch candidate) |
| AI-753 | mixed | ✔ promoted (branch candidate) |
| AI-754 | mixed | ✔ promoted (amended, branch candidate) |
| AI-758 | mixed | ● active (branch candidate) |
| AI-759 | static analysis | ● active (branch candidate) |
| AI-760 | static analysis | ● active (branch candidate) |
| AI-761 | static analysis | ● active (branch candidate) |
| AI-762 | static analysis | ✔ promoted (branch candidate) |
| AI-763 | static analysis | ✔ promoted (branch candidate) |
| AI-764 | static analysis | ✔ promoted (branch candidate) |
| AI-765 | static analysis | ✔ promoted (branch candidate) |
| AI-768 | static analysis | ● active (branch candidate) |
| AI-769 | static analysis | ● active (branch candidate) |
| AI-770 | static analysis | ● active (branch candidate) |
| AI-771 | static analysis | ● active (branch candidate) |
| AI-772 | static analysis | ● active (branch candidate) |
| AI-773 | static analysis | ● active (branch candidate) |
| AI-1250 | static analysis | ● active (branch candidate) |
| AI-1251 | static analysis | ● active (branch candidate) |
| AI-1252 | static analysis | ● active (branch candidate) |
| AI-776 | static analysis | ● active (branch candidate, amended) |
| AI-777 | static analysis | ● active (branch candidate) |
| AI-778 | static analysis | ● active (branch candidate) |
| AI-779 | static analysis | ● active (branch candidate) |
| AI-780 | static analysis | ● active (branch candidate) |
| AI-781 | static analysis | ● active (branch candidate) |
| AI-782 | mixed | ● active (branch candidate) |
| AI-784 | static analysis | ● active (branch candidate) |
| AI-785 | static analysis | ● active (branch candidate, amended) |
| AI-786 | static analysis | ● active (branch candidate, amended) |
| AI-787 | static analysis | ● active (branch candidate) |
| AI-788 | static analysis | ● active (branch candidate, amended) |
| AI-789 | static analysis | ● active (branch candidate, amended) |
| AI-796 | static analysis | ✔ promoted (branch candidate) |
| AI-797 | static analysis | ✔ promoted (amended, branch candidate) |
| AI-792 | static analysis | ● active (branch candidate, amended) |
| AI-793 | static analysis | ● active (branch candidate, amended) |
| AI-794 | mixed | ● active (branch candidate) |
| AI-798 | static analysis | ● active (amended) |
| AI-799 | static analysis | ● active (amended) |
| AI-800 | static analysis | ● active (amended) |
| AI-801 | static analysis | ● active (amended) |
| AI-962 | static analysis | ● active |
| AI-963 | static analysis | ● active |
| AI-964 | static analysis | ● active |
| AI-965 | static analysis | ● active (amended) |
| AI-966 | static analysis | ● active |
| AI-967 | static analysis | ● active |
| AI-968 | static analysis | ● active (amended) |
| AI-969 | static analysis | ● active (amended) |
| AI-1076 | static analysis | ● active |
| AI-942 | static analysis | ● active (amended) |
| AI-943 | static analysis | ● active |
| AI-944 | static analysis | ● active |
| AI-945 | static analysis | ● active |
| AI-946 | static analysis | ● active |
| AI-947 | static analysis | ● active (amended) |
| AI-948 | static analysis | ● active (amended) |
| AI-949 | static analysis | ● active |
| AI-950 | static analysis | ● active |
| AI-922 | static analysis | ● active |
| AI-923 | static analysis | ● active (amended) |
| AI-924 | static analysis | ● active (amended) |
| AI-925 | static analysis | ● active |
| AI-926 | static analysis | ● active |
| AI-927 | static analysis | ● active (amended) |
| AI-928 | static analysis | ● active |
| AI-929 | static analysis | ● active |
| AI-1111 | static analysis | ● active |
| AI-1112 | static analysis | ● active (amended) |
| AI-1113 | static analysis | ● active (amended) |
| AI-1114 | static analysis | ● active |
| AI-1146 | static analysis | ✔ promoted |
| AI-1147 | mixed | ✔ promoted |
| AI-1091 | static analysis | ● active |
| AI-1092 | static analysis | ● active (partially retracted, amended) |
| AI-1093 | static analysis | ● active (amended) |
| AI-1094 | static analysis | ● active |
| AI-1161 | static analysis | ● active |
| AI-1162 | static analysis | ● active |
| AI-1163 | static analysis | ● active |
| AI-1176 | static analysis | ● active (amended) |
| AI-1177 | static analysis | ● active |
| AI-1178 | static analysis | ● active |
| AI-1218 | static analysis | ● active (branch candidate) |
| AI-1219 | static analysis | ● active (branch candidate) |
| AI-1220 | static analysis | ● active (branch candidate) |
| AI-1221 | static analysis | ● active (branch candidate) |
| AI-1222 | static analysis | ● active (branch candidate, amended) |
| AI-1223 | static analysis | ● active (branch candidate) |
| AI-1232 | static analysis | ● active (branch candidate) |
| AI-1233 | static analysis | ● active (branch candidate) |
| AI-1240 | static analysis | ✔ promoted (branch candidate) |
| AI-1241 | static analysis | ✔ promoted (branch candidate) |
| AI-1242 | static analysis | ✔ promoted (branch candidate) |
| AI-1258 | static analysis | ● active (branch candidate, amended) |
| AI-1259 | static analysis | ● active (branch candidate) |
| AI-1260 | static analysis | ● active (branch candidate) |
| AI-1261 | static analysis | ● active (branch candidate) |
| AI-1264 | static analysis | ● active |
| AI-1273 | static analysis | ● active (amended) |
| AI-1274 | static analysis | ● active |
| AI-1267 | static analysis | ● active |
| AI-1268 | static analysis | ● active |
| AI-1179 | static analysis | ● active |
| AI-1276 | static analysis | ● active |
| AI-1277 | static analysis | ● active |
| AI-1278 | static analysis | ● active |
| AI-1290 | static analysis | ● active |
| AI-1291 | static analysis | ● active (amended) |
| AI-1297 | static analysis | ● active |
| AI-1298 | static analysis | ● active |
| AI-1292 | static analysis | ● active |
| AI-1293 | static analysis | ● active |
| AI-1294 | static analysis | ● active |
| AI-1295 | static analysis | ● active |
| AI-1296 | static analysis | ● active |
| AI-1303 | static analysis | ● active |
| AI-1304 | static analysis | ● active |
| AI-1305 | static analysis | ● active |
| AI-1306 | static analysis | ● active |
| AI-1307 | static analysis | ● active (amended) |
| AI-1310 | static analysis | ● active |
| AI-1311 | static analysis | ● active |
| AI-1316 | static analysis | ● active |
| AI-1340 | static analysis | ● active |
| AI-1322 | static analysis | ● active |
| AI-1351 | static analysis | ● active (amended) |
| AI-1357 | static analysis | ● active |
| AI-1358 | static analysis | ● active (amended) |
| AI-1380 | static analysis | ● active |
| AI-1381 | static analysis | ● active (amended) |
| AI-1382 | static analysis | ● active |
| AI-1383 | static analysis | ● active (amended) |
| AI-1360 | static analysis | ● active (partially retracted, amended) |
| AI-1361 | static analysis | ● active (amended) |
| AI-1362 | static analysis | ● active |
| AI-1363 | static analysis | ● active (amended) |
| AI-1364 | static analysis | ● active |
| AI-1365 | static analysis | ● active (amended) |
| AI-1400 | static analysis | ● active |
| AI-1401 | static analysis | ● active |
| AI-1402 | static analysis | ● active |
| AI-1403 | static analysis | ● active (amended) |
| AI-1410 | static analysis | ● active |
| AI-1440 | static analysis | ● active |
| AI-1441 | static analysis | ● active (amended) |
| AI-1450 | static analysis | ● active (amended) |
| AI-1451 | static analysis | ● active (amended) |
| AI-1452 | static analysis | ● active |
| AI-1470 | static analysis | ● active |
| AI-1471 | static analysis | ● active (amended) |
| AI-1472 | static analysis | ● active |
| AI-1473 | static analysis | ● active (amended) |
| AI-1490 | static analysis | ● active |
| AI-1510 | static analysis | ● active |
| AI-1511 | static analysis | ● active |
| AI-1512 | static analysis | ● active |
| AI-1411 | static analysis | ● active (amended) |
| AI-1558 | static analysis | ✔ promoted |
| AI-1559 | static analysis | ✔ promoted |
| AI-1560 | static analysis | ✔ promoted (amended) |
| AI-1561 | static analysis | ✔ promoted |
| AI-1538 | static analysis | ● active (amended, branch candidate) |
| AI-1539 | static analysis | ● active (branch candidate) |
| AI-1540 | static analysis | ● active (branch candidate) |
| AI-1541 | static analysis | ● active (branch candidate) |
| AI-1542 | static analysis | ● active (branch candidate) |
| AI-1543 | static analysis | ● active (branch candidate) |
| AI-1530 | static analysis | ✔ promoted |
| AI-1531 | static analysis | ✔ promoted |
| AI-1532 | static analysis | ✔ promoted |
| AI-1533 | static analysis | ✔ promoted |
| AI-1534 | static analysis | ✔ promoted |
| AI-1535 | static analysis | ✔ promoted |
| AI-1578 | static analysis | ● active |
| AI-1579 | static analysis | ● active (amended) |
| AI-1580 | static analysis | ● active (amended) |
| AI-1581 | static analysis | ● active |
| AI-1598 | static analysis | ✔ promoted |
| AI-1599 | static analysis | ✔ promoted |
| AI-1600 | static analysis | ✔ promoted |
| AI-1601 | static analysis | ✔ promoted |
| AI-1610 | static analysis | ✔ promoted |
| AI-1611 | static analysis | ✔ promoted (amended) |
| AI-1612 | static analysis | ✔ promoted |
| AI-1613 | static analysis | ✔ promoted |
| AI-1622 | static analysis | ✔ promoted |
| AI-1623 | static analysis | ✔ promoted |
| AI-1624 | static analysis | ✔ promoted |
| AI-1625 | static analysis | ✔ promoted |
| AI-1634 | static analysis | ✔ promoted |
| AI-1635 | static analysis | ✔ promoted |
| AI-1636 | static analysis | ✔ promoted (amended) |
| AI-1646 | static analysis | ✔ promoted |
| AI-1647 | static analysis | ✔ promoted |
| AI-1658 | static analysis | ● active |
| AI-1638 | static analysis | ✔ promoted (amended) |
| AI-1639 | mixed | ✔ promoted (amended) |
| AI-1640 | static analysis | ✔ promoted (amended) |
| AI-1641 | static analysis | ✔ promoted |
| AI-1642 | static analysis | ✔ promoted (amended) |
| AI-1643 | mixed | ✔ promoted |
| AI-1644 | static analysis | ✔ promoted (amended) |
| AI-1664 | static analysis | ● active (branch candidate, amended) |
| AI-1670 | static analysis | ✔ promoted (branch candidate) |
| AI-1671 | static analysis | ✔ promoted (branch candidate) |
| AI-1676 | static analysis | ● active (amended, branch candidate) |
| AI-1743 | static analysis | ● active (branch candidate) |
| AI-1828 | static analysis | ✔ promoted |
| AI-1829 | static analysis | ✔ promoted |
| AI-1838 | static analysis | ✔ promoted |
| AI-1843 | mixed | ● active (amended) |
| AI-1853 | mixed | ● active |
| AI-1896 | static analysis | ✔ promoted (branch candidate) |
| AI-1897 | static analysis | ✔ promoted (branch candidate) |
| AI-1910 | static analysis | ✔ promoted (branch candidate) |
| AI-1911 | static analysis | ✔ promoted (branch candidate) |
| AI-1915 | static analysis | ✔ promoted (branch candidate) |
| AI-1916 | static analysis | ✔ promoted (branch candidate) |
| AI-1917 | static analysis | ✔ promoted (branch candidate) |
| AI-1918 | static analysis | ✔ promoted (branch candidate) |

## Ledger alm

| ID | Method | Status |
|---|---|---|
| ALM-T9CONTROL-175 | static analysis | ✔ promoted |
| ALM-T9ACTOR-176 | static analysis | ✔ promoted (amended) |
| ALM-HDR-001 | static analysis | ● active (amended) |
| ALM-SEC-002 | static analysis | ● active (amended) |
| ALM-SEC-003 | static analysis | ● active (partially retracted) |
| ALM-SEC-004 | static analysis | ● active (amended) |
| ALM-TRL-005 | mixed | ✖ retracted |
| ALM-HDR-006 | mixed | ✖ retracted |
| ALM-LOC-007 | mixed | ● active |
| ALM-META-008 | mixed | ● active (amended) |
| ALM-META-009 | static analysis | ● active (partially retracted) |
| ALM-META-010 | mixed | ● active (amended) |
| ALM-GRID-011 | mixed | ● active (partially retracted) |
| ALM-GRID-012 | static analysis | ● active (amended, superseded) |
| ALM-GRID-013 | static analysis | ● active |
| ALM-GRID-014 | static analysis | ● active (amended) |
| ALM-TERR-015 | static analysis | ● active (amended, superseded, partially retracted) |
| ALM-TERR-016 | static analysis | ● active (amended, partially retracted) |
| ALM-CNT-017 | static analysis | ● active (amended) |
| ALM-UNIT-018 | mixed | ● active (amended, partially retracted) |
| ALM-OBJ-019 | static analysis | ● active (amended, partially retracted) |
| ALM-GRP-020 | mixed | ● active (amended) |
| ALM-TRIG-021 | mixed | ● active (amended) |
| ALM-TRIG-022 | static analysis | ● active (amended) |
| ALM-CODE-023 | static analysis | ● active |
| ALM-META-024 | static analysis | ● active (amended) |
| ALM-META-025 | static analysis | ● active (amended) |
| ALM-META-026 | static analysis | ● active (amended, superseded, partially retracted) |
| ALM-META-027 | mixed | ● active (partially retracted) |
| ALM-META-028 | static analysis | ● active (amended, partially retracted) |
| ALM-HDR-029 | mixed | ✖ retracted (superseded) |
| ALM-TRL-030 | static analysis | ✖ retracted |
| ALM-FRAME-031 | static analysis | ● active (partially retracted) |
| ALM-GRID-032 | static analysis | ● active |
| ALM-PLACE-033 | static analysis | ● active |
| ALM-OBJ-034 | static analysis | ● active (amended, superseded) |
| ALM-CLS-035 | static analysis | ● active (amended) |
| ALM-CLS-036 | static analysis | ● active (amended) |
| ALM-CLS-037 | static analysis | ● active (amended) |
| ALM-CLS-038 | static analysis | ● active (amended, partially retracted) |
| ALM-OWN-039 | static analysis | ● active (amended) |
| ALM-UNIT-040 | static analysis | ● active (amended, superseded, partially retracted) |
| ALM-GRP-041 | static analysis | ● active (partially retracted, superseded) |
| ALM-CLS-042 | mixed | ● active (amended) |
| ALM-TERR-043 | static analysis | ● active |
| ALM-TRIG-044 | static analysis | ● active |
| ALM-TRIG-045 | static analysis | ● active |
| ALM-TRIG-046 | static analysis | ● active (amended) |
| ALM-TRIG-047 | static analysis | ● active (partially retracted) |
| ALM-UNIT-048 | mixed | ● active |
| ALM-TRIG-049 | mixed | ● active (amended, partially retracted) |
| ALM-TRIG-050 | static analysis | ● active (amended) |
| ALM-CLS-051 | static analysis | ● active (amended) |
| ALM-CLS-052 | static analysis | ● active |
| ALM-CLS-053 | static analysis | ● active |
| ALM-CLS-054 | static analysis | ● active (amended, partially retracted) |
| ALM-REQ-055 | static analysis | ● active (amended) |
| ALM-REQ-056 | static analysis | ● active (partially retracted, amended) |
| ALM-ORD-057 | static analysis | ● active (partially retracted) |
| ALM-META-058 | static analysis | ● active |
| ALM-RDR-059 | static analysis | ● active (amended, partially retracted) |
| ALM-CORP-060 | mixed | ● active |
| ALM-OBJ-061 | static analysis | ● active |
| ALM-OBJ-062 | static analysis | ● active |
| ALM-CLS-063 | static analysis | ● active |
| ALM-LIM-064 | static analysis | ● active |
| ALM-SACK-065 | static analysis | ● active |
| ALM-SACK-066 | static analysis | ● active |
| ALM-LIM-067 | static analysis | ● active (amended, partially retracted) |
| ALM-ORD-068 | static analysis | ● active |
| ALM-PLAYER-069 | static analysis | ● active (amended, superseded) |
| ALM-MODE-070 | static analysis | ● active |
| ALM-EFFREC-071 | mixed | ● active |
| ALM-EFFLINK-072 | static analysis | ● active (amended) |
| ALM-EFFPOP-073 | mixed | ● active |
| ALM-M40-074 | mixed | ● active |
| ALM-TAILMAP-079 | static analysis | ● active |
| ALM-TAILHOLD-080 | static analysis | ● active (amended) |
| ALM-TAILDIR-081 | static analysis | ● active (amended) |
| ALM-TAILU16-082 | static analysis | ● active (amended) |
| ALM-TAILRUN-083 | static analysis | ● active (amended) |
| ALM-TAILVER-084 | static analysis | ● active (amended) |
| ALM-SCALAR-087 | static analysis | ● active (amended, partially retracted) |
| ALM-SCALAR-088 | static analysis | ● active (amended, partially retracted) |
| ALM-SCALAR-089 | mixed | ● active (amended) |
| ALM-CPLAYER-090 | static analysis | ● active (amended) |
| ALM-META-091 | static analysis | ● active |
| ALM-META-092 | static analysis | ● active (amended) |
| ALM-CORP-093 | static analysis | ● active |
| ALM-HEADER-097 | static analysis | ● active |
| ALM-HEADER-098 | mixed | ● active |
| ALM-WRITER-099 | static analysis | ● active |
| ALM-STREAM-100 | static analysis | ● active |
| ALM-CENSUS-101 | mixed | ● active |
| ALM-EDSCALAR-102 | static analysis | ● active |
| ALM-FLAGPATH-109 | static analysis | ✔ promoted |
| ALM-FLAGCORP-110 | mixed | ✔ promoted |
| ALM-PLACESTREAM-111 | static analysis | ✔ promoted |
| ALM-PLACEEDITOR-112 | static analysis | ✔ promoted (amended) |
| ALM-127 | static analysis | ✔ promoted (amended) |
| ALM-128 | static analysis | ✔ promoted |
| ALM-129 | static analysis | ✔ promoted |
| ALM-130 | static analysis | ✔ promoted |
| ALM-TILEMAIN-121 | static analysis | ✔ promoted (amended) |
| ALM-TILEVIEW-122 | static analysis | ✔ promoted |
| ALM-139 | static analysis | ✔ promoted |
| ALM-140 | static analysis | ✔ promoted |
| ALM-COPY-151 | static analysis | ✔ promoted |
| ALM-EDITOR-152 | static analysis | ✔ promoted |
| ALM-EDITOR-153 | static analysis | ✔ promoted |
| ALM-ALIAS-154 | static analysis | ✔ promoted |
| ALM-METACOPY-183 | static analysis | ✔ promoted |
| ALM-METALIFE-184 | static analysis | ✔ promoted |
| ALM-METAEDITOR-185 | static analysis | ✔ promoted |
| ALM-METADEFAULT-186 | static analysis | ✔ promoted (amended, partially retracted) |
| ALM-COUNT-195 | static analysis | ● active |
| ALM-STALE-196 | static analysis | ● active |
| ALM-HDRREAD-197 | static analysis | ● active |
| ALM-SCALAR-198 | static analysis | ● active |
| ALM-READERS-199 | mixed | ● active |
| ALM-FRONTIER-200 | static analysis | ✔ promoted |
| ALM-INGEST-201 | static analysis | ● active |
| ALM-EDITORHDR-202 | static analysis | ✔ promoted |
| ALM-EDITORSCALAR-203 | static analysis | ✔ promoted |
| ALM-EDITCOUNT-204 | static analysis | ✔ promoted |
| ALM-TRIGSTORAGE-163 | static analysis | ✔ promoted |
| ALM-TRIGEDITOR-164 | static analysis | ✔ promoted |
| ALM-TRIGZERO-165 | static analysis | ✔ promoted |
| ALM-TRIGMETA-166 | static analysis | ✔ promoted |
| ALM-RECVSOURCE-207 | static analysis | ✔ promoted (amended) |
| ALM-RECVREAD-208 | static analysis | ✔ promoted (amended) |
| ALM-RECVOBJ-209 | static analysis | ✔ promoted |
| ALM-SUBMIT-210 | static analysis | ✔ promoted |
| ALM-EDITTIME-205 | static analysis | ✔ promoted |
| ALM-HDRLIFE-206 | mixed | ✔ promoted |
| ALM-CATAPULT-213 | mixed | ● active |
| ALM-LOOT-214 | static analysis | ● active (amended) |
| ALM-VIEW-215 | mixed | ● active |
| ALM-NEWMAP-236 | static analysis | ✔ promoted (amended) |
| ALM-NEWMAP-237 | static analysis | ✔ promoted |
| ALM-SAVE-238 | static analysis | ✔ promoted |
| ALM-SAVE-239 | static analysis | ✔ promoted (amended) |
| ALM-SAVE-240 | static analysis | ✔ promoted (amended) |
| ALM-SAVE-252 | static analysis | ● active |
| ALM-SAVE-253 | static analysis | ● active (amended, partially retracted) |
| ALM-SAVE-254 | static analysis | ● active (amended) |
| ALM-SAVE-255 | static analysis | ● active (amended) |
| ALM-SAVE-256 | static analysis | ● active (amended) |
| ALM-NEWMAP-257 | static analysis | ● active (amended) |
| ALM-NEWMAP-258 | static analysis | ● active (amended) |
| ALM-SAVE-260 | static analysis | ● active (amended) |
| ALM-SAVE-261 | static analysis | ● active (amended) |
| ALM-SAVE-262 | static analysis | ● active (amended) |
| ALM-SAVE-263 | static analysis | ● active (amended) |
| ALM-SAVE-264 | static analysis | ● active (amended) |
| ALM-SAVE-268 | static analysis | ● active (amended) |
| ALM-SAVE-269 | static analysis | ● active |
| ALM-SAVE-270 | static analysis | ● active |
| ALM-SAVE-271 | static analysis | ● active (amended) |
| ALM-SAVE-272 | static analysis | ● active |
| ALM-SAVE-273 | static analysis | ● active (amended) |
| ALM-MAPLIFE-226 | static analysis | ✔ promoted |
| ALM-UNITREAD-227 | static analysis | ✔ promoted (amended) |
| ALM-STRUCTREAD-228 | static analysis | ✔ promoted (amended) |
| ALM-HDRTEXT-229 | static analysis | ✔ promoted (amended) |
| ALM-HDRSLOT-230 | mixed | ✔ promoted (amended) |
| ALM-ROSTERREAD-231 | static analysis | ✔ promoted |
| ALM-NODEREAD-232 | static analysis | ✔ promoted |
| ALM-TRIGREAD-233 | static analysis | ✔ promoted |
| ALM-EDITDISP-277 | static analysis | ● active (amended) |
| ALM-EDITUNIT-276 | static analysis | ● active (amended) |
| ALM-EDITUNIT-278 | static analysis | ● active (amended) |
| ALM-EDITDISP-279 | static analysis | ● active (amended) |
| ALM-EDITNODE-280 | static analysis | ● active (amended) |
| ALM-EDITCAST-294 | static analysis | ● active |
| ALM-EDITCAST-295 | static analysis | ● active |
| ALM-EDITCAST-296 | static analysis | ● active |
| ALM-EDITCAST-297 | static analysis | ● active |
| ALM-EDITLINK-298 | static analysis | ● active (amended) |
| ALM-EDITDEL-299 | static analysis | ● active |
| ALM-EDITPASTE-300 | static analysis | ● active (amended) |
| ALM-EDITCLONE-301 | static analysis | ● active (amended) |
| ALM-EDITOBJ-302 | static analysis | ● active (amended) |
| ALM-EDITSTRUCT-303 | static analysis | ● active |
| ALM-EDITUNIT-304 | static analysis | ● active |
| ALM-DLGPLAYERS-286 | static analysis | ● active |
| ALM-DLGPLAYERS-287 | static analysis | ● active |
| ALM-DLGPLAYERS-288 | static analysis | ● active |
| ALM-DLGPLAYERS-289 | static analysis | ● active |
| ALM-DLGINFO-290 | static analysis | ● active |
| ALM-DLGINFO-291 | static analysis | ● active |
| ALM-ROSTERIO-292 | static analysis | ● active |
| ALM-STRCOPY-293 | static analysis | ● active (amended) |
| ALM-MAPLIST-310 | static analysis | ● active |
| ALM-META-311 | static analysis | ● active |
| ALM-T9TAG-312 | static analysis | ● active (amended, partially retracted) |
| ALM-UNITREAD-313 | static analysis | ● active |
| ALM-CPLAYERC-314 | static analysis | ● active |
| ALM-CORP-315 | mixed | ● active |
| ALM-LOAD-320 | static analysis | ● active (amended) |
| ALM-LINK-321 | static analysis | ● active |
| ALM-LINK-322 | static analysis | ● active |
| ALM-OUTCOME-323 | static analysis | ● active |
| ALM-STRUCT-324 | static analysis | ● active |
| ALM-GRID-325 | static analysis | ● active |
| ALM-CORP-326 | mixed | ● active |
| ALM-SCRIPT-327 | static analysis | ● active |
| ALM-EDITT9-328 | static analysis | ● active |
| ALM-T9WORD-329 | static analysis | ● active |
| ALM-T9WORD-330 | mixed | ● active |
| ALM-T9WORD-331 | static analysis | ● active (amended) |
| ALM-EDITCAST-332 | static analysis | ● active |
| ALM-T9CAST-333 | static analysis | ● active (amended) |
| ALM-T9BIND-334 | static analysis | ● active |
| ALM-T9BIND-335 | mixed | ● active |
| ALM-TILE-336 | mixed | ✔ promoted (branch candidate) |
| ALM-TILE-337 | static analysis | ✔ promoted (branch candidate) |
| ALM-TILE-338 | mixed | ✔ promoted (branch candidate) |
| ALM-OWNGOLD-339 | static analysis | ✔ promoted (branch candidate) |
| ALM-OWNGOLD-340 | static analysis | ✔ promoted (branch candidate) |
| ALM-OWNGOLD-341 | static analysis | ✔ promoted (branch candidate) |
| ALM-OWNGOLD-342 | static analysis | ✔ promoted (branch candidate) |
| ALM-OWNGOLD-343 | mixed | ✔ promoted (branch candidate) |
| ALM-345 | static analysis | ● active (branch candidate) |
| ALM-384 | static analysis | ✔ promoted (amended) |
| ALM-385 | static analysis | ✔ promoted (amended) |
| ALM-386 | static analysis | ✔ promoted |
| ALM-387 | static analysis | ✔ promoted |
| ALM-388 | static analysis | ✔ promoted |
| ALM-389 | static analysis | ✔ promoted |
| ALM-390 | static analysis | ✔ promoted |
| ALM-391 | mixed | ✔ promoted |
| ALM-392 | static analysis | ✔ promoted |
| ALM-360 | static analysis | ● active (branch candidate) |
| ALM-361 | static analysis | ● active (branch candidate) |
| ALM-362 | static analysis | ● active (amended, branch candidate) |
| ALM-363 | static analysis | ● active (amended) |
| ALM-364 | static analysis | ● active (amended, branch candidate) |
| ALM-365 | static analysis | ● active (branch candidate) |
| ALM-366 | static analysis | ● active (branch candidate) |
| ALM-367 | static analysis | ● active (amended, branch candidate) |
| ALM-368 | static analysis | ● active (branch candidate) |
| ALM-408 | static analysis | ✔ promoted |
| ALM-409 | static analysis | ✔ promoted |
| ALM-410 | static analysis | ✔ promoted (amended) |
| ALM-420 | mixed | ● active (branch candidate) |

## Ledger anim

| ID | Method | Status |
|---|---|---|
| ANIM-CLOCK-001 | static analysis | ● active |
| ANIM-STATE-002 | static analysis | ● active (amended) |
| ANIM-PHASE-003 | static analysis | ● active (amended) |
| ANIM-RUN-004 | static analysis | ● active |
| ANIM-MSG-005 | static analysis | ● active (partially retracted) |
| ANIM-DIR-006 | static analysis | ● active |
| ANIM-DEATH-007 | static analysis | ● active (amended, partially retracted) |
| ANIM-OBJ-008 | static analysis | ● active (amended, partially retracted) |
| ANIM-IDLE-009 | static analysis | ● active |
| ANIM-IDLE-010 | mixed | ● active |
| ANIM-TICK-011 | static analysis | ● active |
| ANIM-VT-012 | static analysis | ● active (partially retracted, amended) |
| ANIM-WALK-013 | static analysis | ● active |
| ANIM-WALK-014 | static analysis | ● active |
| ANIM-WALK-015 | static analysis | ● active |
| ANIM-AMBIENT-016 | static analysis | ● active |
| ANIM-PACE-017 | static analysis | ● active |
| ANIM-ARM-018 | static analysis | ● active |
| ANIM-BLOW-019 | static analysis | ● active (amended, partially retracted) |
| ANIM-NUM-020 | static analysis | ● active (amended) |
| ANIM-NUM-021 | static analysis | ● active |
| ANIM-SND-022 | static analysis | ● active (amended, partially retracted) |
| ANIM-STATE-023 | static analysis | ● active |
| ANIM-CLOCK-024 | static analysis | ● active |
| ANIM-094 | static analysis | ✔ promoted |
| ANIM-095 | static analysis | ✔ promoted (amended) |
| ANIM-096 | static analysis | ✔ promoted (amended) |
| ANIM-119 | static analysis | ● active |
| ANIM-120 | static analysis | ● active (amended) |
| ANIM-PROJ-025 | static analysis | ● active (amended, partially retracted) |
| ANIM-PROJ-026 | static analysis | ● active (partially retracted) |
| ANIM-CAST-027 | static analysis | ● active |
| ANIM-PHASECLOCK-028 | static analysis | ● active (amended, partially retracted) |
| ANIM-BOLTDRAW-034 | static analysis | ✔ promoted (partially retracted) |
| ANIM-BOLTRAMP-035 | static analysis | ✔ promoted (amended) |
| ANIM-AREAPHASE-029 | static analysis | ● active |
| ANIM-AREAOFFSET-030 | static analysis | ● active |
| ANIM-AREANOSTATE-031 | static analysis | ● active |
| ANIM-AREATRANS-032 | static analysis | ● active |
| ANIM-WALLFIREFRAME-033 | static analysis | ● active |
| ANIM-PARK-039 | static analysis | ● active |
| ANIM-044 | static analysis | ✔ promoted |
| ANIM-045 | mixed | ✔ promoted |
| ANIM-046 | mixed | ✔ promoted |
| ANIM-047 | mixed | ✔ promoted (partially retracted) |
| ANIM-071 | static analysis | ● active (amended) |
| ANIM-072 | static analysis | ● active |
| ANIM-073 | mixed | ● active |
| ANIM-074 | static analysis | ● active (amended) |
| ANIM-075 | static analysis | ● active (amended, partially retracted) |
| ANIM-REGISTER-083 | static analysis | ✔ promoted (amended) |
| ANIM-CATEGORY-084 | static analysis | ✔ promoted |
| ANIM-CELL-085 | static analysis | ✔ promoted |
| ANIM-AIRPASS-086 | static analysis | ✔ promoted |
| ANIM-DRAWGATE-087 | static analysis | ✔ promoted |
| ANIM-WALKORDER-088 | mixed | ✔ promoted |
| ANIM-097 | static analysis | ✔ promoted |
| ANIM-098 | static analysis | ✔ promoted |
| ANIM-099 | static analysis | ✔ promoted |
| ANIM-100 | static analysis | ✔ promoted |
| ANIM-101 | static analysis | ● active |
| ANIM-102 | static analysis | ● active |
| ANIM-103 | static analysis | ● active (amended) |
| ANIM-109 | static analysis | ● active |
| ANIM-110 | static analysis | ● active (amended) |
| ANIM-111 | static analysis | ● active |
| ANIM-112 | static analysis | ● active |
| ANIM-113 | static analysis | ● active (amended) |
| ANIM-114 | static analysis | ● active (amended) |
| ANIM-115 | static analysis | ● active (amended) |
| ANIM-121 | static analysis | ● active |
| ANIM-122 | static analysis | ● active |
| ANIM-123 | static analysis | ● active |
| ANIM-124 | static analysis | ● active |
| ANIM-125 | static analysis | ● active |
| ANIM-126 | static analysis | ● active (amended) |
| ANIM-127 | static analysis | ● active (amended) |
| ANIM-128 | static analysis | ● active |
| ANIM-105 | static analysis | ● active |
| ANIM-106 | static analysis | ● active |
| ANIM-107 | static analysis | ● active |
| ANIM-108 | static analysis | ● active |
| ANIM-116 | static analysis | ● active |
| ANIM-117 | static analysis | ● active (amended, partially retracted) |
| ANIM-118 | static analysis | ● active |
| ANIM-129 | static analysis | ✔ promoted |
| ANIM-130 | static analysis | ✔ promoted (amended) |
| ANIM-131 | static analysis | ✔ promoted (amended) |
| ANIM-132 | static analysis | ✔ promoted |
| ANIM-133 | static analysis | ✔ promoted |
| ANIM-134 | static analysis | ✔ promoted |
| ANIM-135 | static analysis | ✔ promoted |
| ANIM-136 | static analysis | ✔ promoted |
| ANIM-138 | static analysis | ✔ promoted |
| ANIM-139 | static analysis | ✔ promoted (amended) |
| ANIM-140 | static analysis | ✔ promoted (amended) |
| ANIM-142 | static analysis | ✔ promoted |
| ANIM-143 | static analysis | ✔ promoted |
| ANIM-144 | static analysis | ✔ promoted |
| ANIM-145 | static analysis | ✔ promoted |
| ANIM-147 | static analysis | ✔ promoted |
| ANIM-148 | static analysis | ✔ promoted |
| ANIM-149 | static analysis | ✔ promoted (amended) |
| ANIM-150 | static analysis | ✔ promoted |
| ANIM-155 | static analysis | ✔ promoted |
| ANIM-156 | static analysis | ✔ promoted |
| ANIM-157 | static analysis | ✔ promoted (amended) |
| ANIM-175 | static analysis | ● active |
| ANIM-176 | static analysis | ● active |
| ANIM-177 | static analysis | ● active |
| ANIM-164 | static analysis | ● active (branch candidate) |
| ANIM-166 | mixed | ● active (branch candidate) |
| ANIM-163 | static analysis | ● active (branch candidate) |
| ANIM-TELEPORT-167 | static analysis | ● active (branch candidate, amended) |
| ANIM-TELEPORT-168 | static analysis | ● active (branch candidate, amended) |
| ANIM-TELEPORT-169 | static analysis | ● active (branch candidate, amended) |
| ANIM-TELEPORT-171 | static analysis | ● active (branch candidate) |
| ANIM-TELEPORT-172 | static analysis | ● active (branch candidate) |
| ANIM-183 | static analysis | ● active |
| ANIM-184 | static analysis | ● active |
| ANIM-185 | static analysis | ● active |
| ANIM-186 | static analysis | ● active |
| ANIM-194 | static analysis | ✔ promoted (branch candidate) |
| ANIM-195 | mixed | ✔ promoted (branch candidate) |
| ANIM-199 | static analysis | ● active |
| ANIM-209 | static analysis | ● active (amended) |
| ANIM-259 | static analysis | ● active (amended) |
| ANIM-260 | static analysis | ● active |
| ANIM-279 | static analysis | ● active |
| ANIM-280 | static analysis | ● active |
| ANIM-281 | static analysis | ● active (amended) |
| ANIM-282 | static analysis | ● active (amended) |
| ANIM-289 | static analysis | ● active |
| ANIM-249 | static analysis | ✔ promoted |
| ANIM-250 | static analysis | ✔ promoted |
| ANIM-251 | static analysis | ✔ promoted |
| ANIM-447 | static analysis | ● active |
| ANIM-448 | static analysis | ● active |
| ANIM-449 | static analysis | ● active |
| ANIM-411 | static analysis | ● active |
| ANIM-311 | static analysis | ● active |
| ANIM-312 | static analysis | ● active |
| ANIM-313 | static analysis | ● active (amended) |
| ANIM-314 | static analysis | ● active |
| ANIM-387 | static analysis | ● active (amended) |
| ANIM-388 | static analysis | ● active (amended) |
| ANIM-323 | static analysis | ✔ promoted |
| ANIM-324 | static analysis | ✔ promoted |
| ANIM-325 | static analysis | ✔ promoted |
| ANIM-479 | static analysis | ✔ promoted |
| ANIM-480 | static analysis | ✔ promoted |
| ANIM-481 | mixed | ✔ promoted |
| ANIM-327 | static analysis | ● active (amended) |
| ANIM-328 | static analysis | ● active |
| ANIM-329 | static analysis | ● active (amended) |
| ANIM-330 | static analysis | ● active |
| ANIM-435 | static analysis | ● active |
| ANIM-436 | static analysis | ● active (amended) |
| ANIM-437 | static analysis | ● active |
| ANIM-438 | static analysis | ● active |
| ANIM-439 | static analysis | ● active |
| ANIM-440 | static analysis | ● active |
| ANIM-482 | static analysis | ✔ promoted |
| ANIM-501 | static analysis | ● active |
| ANIM-502 | static analysis | ● active |
| ANIM-503 | static analysis | ● active |
| ANIM-491 | static analysis | ● active (amended) |
| ANIM-525 | static analysis | ✔ promoted |
| ANIM-549 | static analysis | ✔ promoted |
| ANIM-550 | static analysis | ✔ promoted |
| ANIM-551 | static analysis | ✔ promoted |
| ANIM-573 | static analysis | ✔ promoted |
| ANIM-574 | static analysis | ✔ promoted |
| ANIM-575 | static analysis | ✔ promoted (amended) |
| ANIM-561 | static analysis | ✔ promoted (amended) |
| ANIM-591 | static analysis | ✔ promoted |
| ANIM-586 | static analysis | ✔ promoted (amended) |
| ANIM-601 | static analysis | ● active (branch candidate) |
| ANIM-602 | static analysis | ● active (branch candidate, amended) |
| ANIM-607 | static analysis | ● active (amended, branch candidate) |
| ANIM-608 | static analysis | ● active (branch candidate, amended) |
| ANIM-609 | static analysis | ● active (amended, branch candidate) |
| ANIM-610 | static analysis | ● active (branch candidate) |
| ANIM-631 | static analysis | ● active (branch candidate) |
| ANIM-635 | static analysis | ● active (amended, branch candidate) |
| ANIM-650 | static analysis | ● active (branch candidate) |
| ANIM-651 | static analysis | ● active (amended, branch candidate) |
| ANIM-670 | static analysis | ● active (branch candidate) |
| ANIM-700 | static analysis | ● active (branch candidate) |
| ANIM-705 | static analysis | ● active (branch candidate) |
| ANIM-710 | static analysis | ● active (branch candidate) |
| ANIM-725 | static analysis | ● active (branch candidate) |
| ANIM-735 | static analysis | ● active |
| ANIM-736 | static analysis | ● active |
| ANIM-765 | static analysis | ✔ promoted |
| ANIM-775 | static analysis | ✔ promoted (amended) |
| ANIM-770 | static analysis | ● active (amended) |
| ANIM-789 | static analysis | ● active (amended) |
| ANIM-797 | static analysis | ● active (branch candidate) |
| ANIM-800 | static analysis | ✔ promoted (branch candidate, amended) |
| ANIM-803 | static analysis | ● active (branch candidate) |

## Ledger databin

| ID | Method | Status |
|---|---|---|
| DAT-LOC-001 | static analysis | ● active (amended) |
| DAT-OBJ-002 | static analysis | ● active (amended, partially retracted) |
| DAT-GRAM-003 | static analysis | ● active |
| DAT-SCHEMA-004 | static analysis | ● active |
| DAT-SCHEMA-007 | static analysis | ● active |
| DAT-HUMANS-008 | static analysis | ● active (amended, partially retracted) |
| DAT-HUMANS-009 | static analysis | ● active |
| DAT-ACT-006 | static analysis | ● active (amended, partially retracted) |
| DAT-BLD-005 | static analysis | ● active |
| DAT-MATMASK-020 | static analysis | ● active |
| DAT-ITEMNAME-010 | mixed | ● active |
| DAT-NAMES-016 | static analysis | ● active |
| DAT-DOC-021 | mixed | ✔ promoted |
| DAT-STRARRAY-022 | static analysis | ✔ promoted |
| DAT-WEAPCELLS-023 | mixed | ✔ promoted |
| DAT-CSVCELL-028 | static analysis | ✔ promoted |
| DAT-LOAD-032 | static analysis | ✔ promoted (amended) |
| DAT-CELLTEXT-033 | static analysis | ✔ promoted |
| DAT-PARENT-034 | static analysis | ✔ promoted |
| DAT-LIST-035 | static analysis | ✔ promoted |
| DAT-NAMEROW-036 | static analysis | ✔ promoted |
| DAT-044 | static analysis | ● active (branch candidate) |
| DAT-ROWLEN-050 | static analysis | ● active (branch candidate) |
| DAT-REGTEXT-051 | static analysis | ● active (branch candidate) |
| DAT-ROWCOUNT-066 | static analysis | ● active (amended, branch candidate) |
| DAT-RUNTABLE-076 | static analysis | ● active (branch candidate) |
| DAT-081 | static analysis | ● active (branch candidate) |
| DAT-TITLES-086 | static analysis | ● active (branch candidate) |
| DAT-101 | static analysis | ● active (branch candidate, amended) |
| DAT-102 | static analysis | ● active (branch candidate) |
| DAT-103 | static analysis | ● active (branch candidate) |
| DAT-104 | static analysis | ● active (branch candidate) |
| DAT-106 | static analysis | ● active (branch candidate) |
| DAT-121 | static analysis | ● active (branch candidate) |
| DAT-122 | static analysis | ● active (branch candidate) |
| DAT-136 | static analysis | ● active (branch candidate) |
| DAT-137 | static analysis | ● active (branch candidate) |
| DAT-141 | static analysis | ● active (branch candidate, amended) |
| DAT-151 | static analysis | ● active (branch candidate) |
| DAT-161 | static analysis | ● active (branch candidate) |
| DAT-162 | static analysis | ● active (branch candidate) |

## Ledger dialogue

| ID | Method | Status |
|---|---|---|
| DLG-WIN-001 | static analysis | ● active (amended) |
| DLG-PATH-002 | static analysis | ● active (partially retracted, amended) |
| DLG-ABSENT-003 | static analysis | ● active |
| DLG-EMPTY-004 | static analysis | ● active (amended) |
| DLG-LIFE-005 | static analysis | ● active (amended, partially retracted) |
| DLG-READ-006 | static analysis | ● active |
| DLG-MARKUP-007 | static analysis | ● active (amended) |
| DLG-FACE-008 | static analysis | ● active |
| DLG-WRAP-009 | static analysis | ● active (amended, partially retracted) |
| DLG-LANG-010 | mixed | ● active |
| DLG-READER-011 | mixed | ● active (amended) |
| DLG-STOP-012 | static analysis | ● active |
| DLG-DIM-013 | static analysis | ● active (amended, partially retracted) |
| DLG-CLOCK-014 | static analysis | ● active |
| DLG-DRAW-015 | static analysis | ● active (amended) |
| DLG-ENTRY-016 | static analysis | ● active |
| DLG-MODAL-017 | static analysis | ● active |
| DLG-NPCTAG-018 | static analysis | ● active |
| DLG-NPCTAG-019 | static analysis | ● active (amended, partially retracted) |
| DLG-FIGURE-020 | static analysis | ● active (amended) |
| DLG-FIGURE-021 | static analysis | ● active |
| DLG-SPEAKER-022 | static analysis | ● active (amended) |
| DLG-SPEAKER-023 | static analysis | ● active |
| DLG-DRESS-024 | mixed | ● active (amended, partially retracted) |
| DLG-SPEAKER-041 | static analysis | ● active (amended) |
| DLG-SYNTH-042 | static analysis | ● active (amended) |
| DLG-FACEBYTE-043 | static analysis | ● active |
| DLG-MSGNUM-025 | static analysis | ● active |
| DLG-MISSION-026 | static analysis | ● active (amended) |
| DLG-TAGARM-027 | static analysis | ● active (amended) |
| DLG-SOUND-028 | static analysis | ● active |
| DLG-ZEROARM-029 | static analysis | ● active |
| DLG-INNVOICE-030 | static analysis | ● active (amended) |
| DLG-PANEL-035 | static analysis | ✔ promoted (amended) |
| DLG-PORTRAIT-036 | static analysis | ✔ promoted (amended, partially retracted) |
| DLG-RECT-037 | static analysis | ● active (amended, partially retracted) |
| DLG-LINE-038 | static analysis | ✔ promoted (amended) |
| DLG-BUTTON-039 | static analysis | ✔ promoted (amended) |
| DLG-KEYS-040 | static analysis | ● active (amended) |
| DIALOGUE-054 | static analysis | ✔ promoted |
| DIALOGUE-055 | static analysis | ✔ promoted (amended) |
| DIALOGUE-056 | static analysis | ✔ promoted (amended) |
| DIALOGUE-057 | static analysis | ✔ promoted |
| DIALOGUE-044 | static analysis | ✔ promoted |
| DIALOGUE-045 | static analysis | ✔ promoted |
| DIALOGUE-048 | static analysis | ● active |
| DIALOGUE-049 | static analysis | ● active |
| DIALOGUE-050 | static analysis | ● active |
| DIALOGUE-051 | mixed | ● active |
| DIALOGUE-060 | static analysis | ✔ promoted |
| DIALOGUE-061 | static analysis | ✔ promoted |
| DIALOGUE-062 | mixed | ✔ promoted (amended) |
| DIALOGUE-063 | static analysis | ✔ promoted |
| DIALOGUE-064 | static analysis | ✔ promoted (amended) |
| DIALOGUE-065 | static analysis | ✔ promoted |
| DIALOGUE-068 | static analysis | ✔ promoted |
| DIALOGUE-069 | static analysis | ✔ promoted |
| DIALOGUE-070 | static analysis | ✔ promoted |
| DLG-REPORT-072 | observation | ● active |
| DLG-VOICE-074 | mixed | ● active |
| DLG-SPEAKER-075 | mixed | ● active |
| DLG-VOICE-076 | mixed | ● active |
| DIALOGUE-080 | static analysis | ● active (branch candidate) |
| DLG-ROLE-083 | mixed | ● active |
| DLG-ROLE-084 | static analysis | ● active |
| DLG-ORDER-085 | static analysis | ● active (amended) |
| DLG-TAGARM-086 | static analysis | ● active |
| DLG-PARTY-087 | static analysis | ● active (amended) |
| DLG-NAME-088 | static analysis | ● active |
| DIALOGUE-101 | static analysis | ● active (amended, branch candidate) |
| DLG-PAGES-091 | static analysis | ● active |
| DLG-PAGES-092 | mixed | ● active |
| DIALOGUE-130 | static analysis | ● active (branch candidate) |

## Ledger fame

| ID | Method | Status |
|---|---|---|
| FAME-HDR-001 | static analysis | ✔ promoted |
| FAME-REC-002 | mixed | ● active (amended) |
| FAME-NAME-003 | mixed | ● active (partially retracted) |
| FAME-SCORE-004 | mixed | ● active (partially retracted) |
| FAME-UNK-005 | mixed | ● active (amended) |
| FAME-DEFAULT-006 | mixed | ● active |
| FAME-WRITE-007 | static analysis | ● active |
| FAME-DEFAULT-008 | static analysis | ● active (amended) |
| FAME-READER-009 | static analysis | ✔ promoted |
| FAME-STRING-010 | static analysis | ✔ promoted |
| FAME-INSERT-011 | static analysis | ✔ promoted |
| FAME-DISPLAY-012 | static analysis | ✔ promoted |
| FAME-TAILS-013 | static analysis | ✔ promoted |
| FAME-PRODUCER-014 | static analysis | ✔ promoted |
| FAME-SEED-015 | static analysis | ✔ promoted |
| FAME-BOUNDARY-016 | static analysis | ✔ promoted |
| FAME-021 | static analysis | ✔ promoted |
| FAME-022 | static analysis | ✔ promoted (amended) |
| FAME-023 | static analysis | ✔ promoted (amended) |
| FAME-024 | static analysis | ✔ promoted (amended) |
| FAME-025 | static analysis | ✔ promoted |
| FAME-026 | static analysis | ● active (amended) |
| FAME-027 | static analysis | ✔ promoted |
| FAME-028 | static analysis | ✔ promoted (amended) |
| FAME-029 | static analysis | ● active (partially retracted) |
| FAME-030 | static analysis | ● active (amended) |
| FAME-031 | static analysis | ● active (amended) |
| FAME-032 | static analysis | ● active |
| FAME-033 | static analysis | ● active |
| FAME-034 | static analysis | ● active (amended) |

## Ledger hero

| ID | Method | Status |
|---|---|---|
| HERO-DEFEAT-136 | static analysis | ● active |
| HERO-STAT-001 | static analysis | ● active |
| HERO-COST-002 | static analysis | ● active |
| HERO-BUY-003 | static analysis | ● active |
| HERO-BUDGET-004 | static analysis | ● active |
| HERO-HP-005 | static analysis | ● active (partially retracted) |
| HERO-MP-006 | static analysis | ● active |
| HERO-SIGHT-007 | static analysis | ● active (amended, superseded, contested) |
| HERO-SPEED-008 | static analysis | ● active (amended, partially retracted) |
| HERO-SKILL-009 | static analysis | ● active (amended) |
| HERO-XP-010 | static analysis | ✖ retracted |
| HERO-COMBAT-011 | static analysis | ● active (partially retracted) |
| HERO-RESIST-012 | static analysis | ● active |
| HERO-CLASS-013 | static analysis | ● active (amended, partially retracted, superseded) |
| HERO-ORDER-014 | static analysis | ● active |
| HERO-CAP-015 | static analysis | ● active |
| HERO-MOD-016 | static analysis | ● active |
| HERO-EQUIP-017 | static analysis | ● active (amended, partially retracted) |
| HERO-ARMOUR-018 | static analysis | ● active (amended, partially retracted) |
| HERO-EFFECT-019 | static analysis | ● active |
| HERO-CLASS-020 | static analysis | ● active |
| HERO-REGEN-021 | static analysis | ● active (amended, partially retracted) |
| HERO-DAMAGE-022 | static analysis | ● active (amended, partially retracted) |
| HERO-CADENCE-023 | static analysis | ● active (amended, partially retracted) |
| HERO-TARGET-024 | static analysis | ● active (amended, partially retracted, contested) |
| HERO-REACH-025 | static analysis | ● active (amended) |
| HERO-DEATH-026 | static analysis | ● active (amended, superseded) |
| HERO-KILL-027 | static analysis | ● active (amended) |
| HERO-AGGRO-028 | static analysis | ● active (amended) |
| HERO-DMG2-029 | static analysis | ● active (partially retracted) |
| HERO-CLAMP-030 | static analysis | ● active |
| HERO-AUTOHIT-031 | static analysis | ● active |
| HERO-HEALTH-032 | static analysis | ● active (amended) |
| HERO-FOLD-033 | static analysis | ● active (amended) |
| HERO-DERIVE-034 | static analysis | ● active |
| HERO-FOLD-035 | static analysis | ● active (amended, partially retracted) |
| HERO-STATDMG-036 | static analysis | ● active |
| HERO-BARE-037 | static analysis | ● active |
| HERO-SHEET-038 | static analysis | ● active |
| HERO-START-039 | static analysis | ● active (amended, partially retracted) |
| HERO-APPEAR-040 | static analysis | ● active |
| HERO-APPEAR-041 | static analysis | ● active |
| HERO-APPEAR-042 | static analysis | ● active (amended) |
| HERO-APPEAR-043 | static analysis | ● active |
| HERO-APPEAR-044 | static analysis | ● active (amended) |
| HERO-APPEAR-045 | static analysis | ● active |
| HERO-APPEAR-046 | static analysis | ● active |
| HERO-APPEAR-047 | static analysis | ● active |
| HERO-APPEAR-048 | static analysis | ● active |
| HERO-APPEAR-049 | static analysis | ● active |
| HERO-APPEAR-050 | static analysis | ● active |
| HERO-APPEAR-051 | static analysis | ● active |
| HERO-APPEAR-052 | static analysis | ● active (amended) |
| HERO-APPEAR-053 | static analysis | ● active |
| HERO-APPEAR-054 | static analysis | ● active (amended) |
| HERO-APPEAR-055 | static analysis | ● active |
| HERO-APPEAR-056 | static analysis | ● active (partially retracted) |
| HERO-FIGURE-057 | static analysis | ● active |
| HERO-FIGURE-058 | static analysis | ● active (amended) |
| HERO-FIGURE-059 | static analysis | ● active (amended) |
| HERO-FIGURE-060 | static analysis | ● active (amended) |
| HERO-FIGURE-061 | static analysis | ● active (amended) |
| HERO-FIGURE-062 | static analysis | ● active (amended) |
| HERO-FIGURE-063 | static analysis | ● active (amended) |
| HERO-FIGURE-064 | static analysis | ● active |
| HERO-DWELL-065 | static analysis | ● active (amended, superseded) |
| HERO-FINISH-066 | static analysis | ● active |
| HERO-DYETICK-067 | static analysis | ● active (amended) |
| HERO-REVIVE-068 | static analysis | ● active |
| HERO-DECAY-069 | static analysis | ● active (amended) |
| HERO-ZERO-070 | static analysis | ● active |
| HERO-HP-071 | static analysis | ● active |
| HERO-HP-072 | static analysis | ● active |
| HERO-SKILLUP-073 | static analysis | ● active |
| HERO-SKILLGATE-074 | mixed | ● active (amended, partially retracted) |
| HERO-SKILLLOSS-075 | static analysis | ● active (amended, partially retracted) |
| HERO-SKILLBUY-076 | static analysis | ● active (amended, partially retracted) |
| HERO-XP-077 | static analysis | ● active |
| HERO-DOLL-078 | static analysis | ● active |
| HERO-START-081 | static analysis | ✔ promoted (amended, partially retracted) |
| HERO-NAME-079 | static analysis | ● active |
| HERO-TYPED-080 | static analysis | ● active |
| HERO-CHARGEN-082 | static analysis | ● active |
| HERO-CHARGEN-083 | static analysis | ● active (amended) |
| HERO-CHARGEN-084 | static analysis | ● active |
| HERO-CHARGEN-085 | static analysis | ● active |
| HERO-GENERAL-086 | static analysis | ● active (amended) |
| HERO-GENERAL-087 | mixed | ● active |
| HERO-GENERAL-088 | static analysis | ● active (amended) |
| HERO-GENERAL-089 | mixed | ● active (amended) |
| HERO-GENERAL-090 | static analysis | ● active |
| HERO-GENERAL-091 | static analysis | ● active |
| HERO-GENERAL-092 | static analysis | ● active (amended) |
| HERO-GENERAL-093 | static analysis | ● active (amended) |
| HERO-ITEMSKILL-096 | static analysis | ● active |
| HERO-104 | static analysis | ● active (amended) |
| HERO-CADENCE-112 | static analysis | ● active |
| HERO-CADENCE-113 | static analysis | ● active |
| HERO-CADENCE-114 | static analysis | ● active |
| HERO-CADENCE-115 | static analysis | ● active (amended, partially retracted) |
| HERO-JOIN-120 | static analysis | ● active |
| HERO-JOIN-121 | mixed | ● active |
| HERO-JOIN-122 | mixed | ● active |
| HERO-JOIN-123 | mixed | ● active |
| HERO-JOIN-124 | mixed | ● active |
| HERO-JOIN-125 | mixed | ● active |
| HERO-JOIN-126 | static analysis | ● active |
| HERO-JOIN-127 | mixed | ● active |
| HERO-JOIN-128 | mixed | ● active |
| HERO-FIGURE-144 | static analysis | ● active |
| HERO-DYINGTICK-145 | static analysis | ● active |
| HERO-CROSSHOLD-146 | static analysis | ● active |
| HERO-163 | static analysis | ● active (amended) |
| HERO-164 | static analysis | ● active |
| HERO-170 | static analysis | ● active (branch candidate) |
| HERO-171 | static analysis | ● active (branch candidate, amended) |
| HERO-172 | static analysis | ✔ promoted (branch candidate) |
| HERO-213 | static analysis | ● active (branch candidate, amended) |
| HERO-214 | static analysis | ● active (branch candidate) |
| HERO-215 | static analysis | ● active (branch candidate, amended) |
| HERO-240 | static analysis | ● active |
| HERO-241 | static analysis | ● active (amended) |
| HERO-242 | static analysis | ● active (amended) |
| HERO-243 | static analysis | ● active |
| HERO-244 | static analysis | ● active |
| HERO-245 | static analysis | ● active |
| HERO-246 | static analysis | ● active |
| HERO-247 | static analysis | ● active (amended) |
| HERO-ROUTE-181 | mixed | ● active |
| HERO-ROUTE-182 | mixed | ● active |
| HERO-187 | static analysis | ✔ promoted (branch candidate) |
| HERO-188 | static analysis | ✔ promoted (branch candidate, amended) |
| HERO-189 | static analysis | ✔ promoted (branch candidate, amended) |
| HERO-190 | static analysis | ✔ promoted (branch candidate) |
| HERO-191 | static analysis | ✔ promoted (branch candidate) |
| HERO-192 | static analysis | ✔ promoted (branch candidate) |
| HERO-194 | static analysis | ✔ promoted (branch candidate, amended) |
| HERO-196 | static analysis | ● active (branch candidate) |
| HERO-197 | static analysis | ● active (branch candidate) |
| HERO-198 | static analysis | ● active (branch candidate) |
| HERO-199 | mixed | ● active (branch candidate) |
| HERO-205 | static analysis | ✔ promoted (branch candidate) |
| HERO-206 | static analysis | ✔ promoted (branch candidate) |
| HERO-207 | static analysis | ● active |
| HERO-209 | static analysis | ● active |
| HERO-216 | static analysis | ● active (amended) |
| HERO-255 | static analysis | ● active (branch candidate) |
| HERO-256 | static analysis | ● active (branch candidate, amended) |
| HERO-230 | static analysis | ● active |
| HERO-250 | static analysis | ● active |
| HERO-251 | static analysis | ● active |
| HERO-252 | static analysis | ● active |
| HERO-253 | static analysis | ● active (amended) |
| HERO-254 | static analysis | ● active |
| HERO-260 | static analysis | ● active (branch candidate) |
| HERO-264 | static analysis | ● active (amended, branch candidate) |
| HERO-265 | static analysis | ● active (branch candidate) |
| HERO-XPCELL-202 | static analysis | ● active (branch candidate) |
| HERO-XPKILL-203 | static analysis | ● active (amended, branch candidate) |
| HERO-XPMAP-204 | mixed | ● active (branch candidate) |
| HERO-268 | static analysis | ● active (amended) |
| HERO-271 | static analysis | ● active |
| HERO-274 | static analysis | ● active |
| HERO-277 | static analysis | ● active |
| HERO-283 | static analysis | ● active |
| HERO-286 | static analysis | ✔ promoted |
| HERO-319 | static analysis | ● active (branch candidate) |
| HERO-329 | static analysis | ● active (branch candidate) |
| HERO-349 | static analysis | ● active (branch candidate) |
| HERO-389 | static analysis | ● active (branch candidate) |
| HERO-394 | static analysis | ● active |
| HERO-395 | static analysis | ● active |
| HERO-396 | static analysis | ● active |
| HERO-397 | static analysis | ● active |
| HERO-398 | static analysis | ● active |
| HERO-453 | static analysis | ✔ promoted (branch candidate) |
| HERO-459 | static analysis | ✔ promoted (branch candidate) |
| HERO-460 | static analysis | ✔ promoted (branch candidate) |

## Ledger inv

| ID | Method | Status |
|---|---|---|
| INV-CORPUS-001 | mixed | ● active |
| INV-SIG-002 | mixed | ● active |
| INV-SIG-003 | static analysis | ● active |
| INV-SIG-004 | mixed | ● active |
| INV-SCOPE-005 | mixed | ● active |
| INV-016 | static analysis | ● active |
| INV-026 | static analysis | ● active (branch candidate) |
| INV-126 | static analysis | ● active (branch candidate) |

## Ledger item

| ID | Method | Status |
|---|---|---|
| ITEM-USE-112 | static analysis | ✔ promoted (amended) |
| ITEM-USE-113 | static analysis | ✔ promoted (amended) |
| ITEM-USE-114 | static analysis | ✔ promoted |
| ITEM-VALUE-115 | static analysis | ✔ promoted |
| ITEM-CLASS-001 | static analysis | ● active |
| ITEM-DEF-002 | static analysis | ● active (partially retracted) |
| ITEM-STACK-003 | static analysis | ● active (amended, partially retracted) |
| ITEM-CONT-004 | static analysis | ● active |
| ITEM-LOAD-005 | static analysis | ● active |
| ITEM-EQUIP-006 | static analysis | ● active (amended, partially retracted) |
| ITEM-CMD-007 | static analysis | ● active (amended, partially retracted) |
| ITEM-DROP-008 | static analysis | ● active (amended) |
| ITEM-PICK-009 | static analysis | ● active (amended, superseded) |
| ITEM-SACK-010 | static analysis | ● active (amended) |
| ITEM-SACK-011 | static analysis | ● active (amended) |
| ITEM-DEATH-012 | static analysis | ● active (amended, partially retracted) |
| ITEM-SPAWN-013 | static analysis | ● active (partially retracted, amended) |
| ITEM-SAVE-014 | static analysis | ● active (amended) |
| ITEM-CARRY-015 | mixed | ● active |
| ITEM-PICK-016 | static analysis | ● active |
| ITEM-SCALE-017 | static analysis | ● active (partially retracted) |
| ITEM-DMGCOL-018 | static analysis | ● active (partially retracted) |
| ITEM-LADDER-019 | static analysis | ● active |
| ITEM-DMGFACT-020 | static analysis | ● active |
| ITEM-WEAPCOL-021 | static analysis | ✔ promoted (amended) |
| ITEM-PANEL-022 | static analysis | ● active (partially retracted) |
| ITEM-APPEAR-023 | static analysis | ● active |
| ITEM-APPEAR-024 | static analysis | ● active (amended) |
| ITEM-APPEAR-025 | static analysis | ● active |
| ITEM-SPAWN-026 | static analysis | ● active |
| ITEM-SPAWN-027 | static analysis | ● active |
| ITEM-OWNED-028 | static analysis | ● active (amended) |
| ITEM-CODE-029 | static analysis | ● active (amended) |
| ITEM-HUMEQ-030 | static analysis | ● active (amended) |
| ITEM-ARMSLOT-031 | static analysis | ● active |
| ITEM-ARMFILL-032 | static analysis | ● active |
| ITEM-ARMFOLD-033 | static analysis | ● active (amended, partially retracted) |
| ITEM-CORPSE-034 | static analysis | ● active |
| ITEM-SUIT-035 | static analysis | ● active (partially retracted, superseded) |
| ITEM-PICT-046 | static analysis | ● active |
| ITEM-PICT-047 | static analysis | ● active |
| ITEM-PICT-048 | static analysis | ● active |
| ITEM-PICT-049 | static analysis | ● active (amended) |
| ITEM-PICT-050 | static analysis | ● active |
| ITEM-PICT-051 | static analysis | ● active |
| ITEM-PICT-052 | static analysis | ● active |
| ITEM-DISPNAME-036 | static analysis | ● active (amended) |
| ITEM-NAMEKEY-037 | static analysis | ● active |
| ITEM-NAMEPOP-038 | mixed | ● active (amended) |
| ITEM-NAMEMISS-039 | static analysis | ● active (amended) |
| ITEM-NAMEPARSE-040 | static analysis | ● active |
| ITEM-BRACE-041 | mixed | ● active (amended) |
| ITEM-NAMELIMIT-042 | static analysis | ● active |
| ITEM-DOC-053 | static analysis | ● active (amended) |
| ITEM-DOC-054 | static analysis | ✔ promoted (amended) |
| ITEM-DOC-069 | static analysis | ✔ promoted |
| ITEM-WEAR-055 | static analysis | ● active (amended, partially retracted) |
| ITEM-WEAR-056 | static analysis | ● active (amended, partially retracted) |
| ITEM-WEAR-057 | static analysis | ● active |
| ITEM-WEAR-058 | static analysis | ● active |
| ITEM-CASTSTATE-056 | static analysis | ● active (amended, partially retracted) |
| ITEM-EFFGRAM-070 | static analysis | ● active |
| ITEM-EFFPOP-071 | mixed | ● active |
| ITEM-EFFOBJ-072 | static analysis | ● active |
| ITEM-EFFMODE-073 | mixed | ● active |
| ITEM-EFFSPLIT-074 | static analysis | ● active |
| ITEM-EFFDISP-075 | static analysis | ● active |
| ITEM-CASTLINK-076 | static analysis | ● active (amended) |
| ITEM-EFFSAVE-077 | static analysis | ● active |
| ITEM-EFFARM-146 | static analysis | ● active |
| ITEM-EFFKEY-147 | static analysis | ● active (amended) |
| ITEM-EFFSYM-148 | static analysis | ● active |
| ITEM-EFFSHIP-149 | mixed | ● active |
| ITEM-AUTHCAST-086 | mixed | ● active |
| ITEM-AUTHDROP-087 | mixed | ● active |
| ITEM-DRAGON-088 | mixed | ● active |
| ITEM-DRAGDROP-089 | mixed | ● active |
| ITEM-MAGVAL-090 | static analysis | ● active (amended, partially retracted) |
| ITEM-PRODUCER-091 | static analysis | ● active |
| ITEM-STARFLAG-096 | static analysis | ● active |
| ITEM-STARSURF-097 | static analysis | ● active |
| ITEM-STARPIX-098 | static analysis | ● active (amended) |
| ITEM-STARPHASE-099 | static analysis | ● active |
| ITEM-STARCOMP-100 | static analysis | ● active |
| ITEM-WHOLE-128 | static analysis | ● active (amended) |
| ITEM-MERGE-129 | static analysis | ● active |
| ITEM-GROUNDMOVE-130 | static analysis | ● active |
| ITEM-EQUIPMOVE-131 | mixed | ● active |
| ITEM-SPELLMOVE-132 | static analysis | ● active |
| ITEM-136 | static analysis | ● active |
| ITEM-137 | static analysis | ● active |
| ITEM-138 | static analysis | ● active (amended) |
| ITEM-PRICETAG-144 | static analysis | ● active |
| ITEM-PICKTEXT-145 | static analysis | ● active (amended) |
| ITEM-152 | static analysis | ● active |
| ITEM-154 | static analysis | ● active |
| ITEM-155 | static analysis | ● active |
| ITEM-156 | static analysis | ● active |
| ITEM-157 | static analysis | ✔ promoted |
| ITEM-158 | static analysis | ✔ promoted |
| ITEM-159 | static analysis | ✔ promoted |
| ITEM-169 | static analysis | ● active |
| ITEM-170 | static analysis | ● active (amended) |
| ITEM-161 | static analysis | ✔ promoted |
| ITEM-162 | static analysis | ✔ promoted (amended) |
| ITEM-MAGROW-177 | static analysis | ● active (amended) |
| ITEM-LOAD-180 | static analysis | ● active (amended) |
| ITEM-SOUND-183 | static analysis | ● active (branch candidate) |
| ITEM-SOUND-184 | mixed | ● active (branch candidate) |
| ITEM-187 | static analysis | ● active (branch candidate, amended) |
| ITEM-191 | static analysis | ✔ promoted (branch candidate) |
| ITEM-192 | static analysis | ✔ promoted (branch candidate) |
| ITEM-193 | mixed | ✔ promoted (branch candidate) |
| ITEM-197 | static analysis | ● active (branch candidate, amended) |
| ITEM-203 | static analysis | ✔ promoted |
| ITEM-204 | static analysis | ✔ promoted |
| ITEM-205 | static analysis | ✔ promoted |
| ITEM-211 | static analysis | ✔ promoted (amended, branch candidate) |
| ITEM-212 | static analysis | ✔ promoted (partially retracted, amended, branch candidate) |
| ITEM-241 | static analysis | ✔ promoted (branch candidate) |
| ITEM-242 | static analysis | ✔ promoted (branch candidate) |
| ITEM-243 | static analysis | ✔ promoted (branch candidate) |
| ITEM-244 | static analysis | ✔ promoted (branch candidate) |
| ITEM-GRANTLINE-215 | static analysis | ● active (branch candidate) |
| ITEM-PURSECALLER-216 | static analysis | ● active (branch candidate) |
| ITEM-219 | static analysis | ✔ promoted (amended) |
| ITEM-220 | static analysis | ✔ promoted |
| ITEM-221 | static analysis | ✔ promoted |
| ITEM-222 | static analysis | ✔ promoted |
| ITEM-223 | static analysis | ✔ promoted |
| ITEM-224 | static analysis | ✔ promoted |
| ITEM-225 | static analysis | ✔ promoted |
| ITEM-231 | static analysis | ✔ promoted |
| ITEM-232 | static analysis | ✔ promoted |
| ITEM-253 | static analysis | ✔ promoted (branch candidate) |
| ITEM-254 | static analysis | ✔ promoted (branch candidate) |
| ITEM-255 | static analysis | ✔ promoted (branch candidate) |
| ITEM-256 | static analysis | ● active (amended) |
| ITEM-257 | static analysis | ● active |
| ITEM-246 | static analysis | ✔ promoted (branch candidate, amended) |
| ITEM-247 | static analysis | ● active (branch candidate) |
| ITEM-248 | static analysis | ✔ promoted (branch candidate) |
| ITEM-249 | static analysis | ✔ promoted (branch candidate) |
| ITEM-250 | static analysis | ✔ promoted (amended, branch candidate) |
| ITEM-269 | static analysis | ● active (amended) |
| ITEM-270 | static analysis | ● active |
| ITEM-271 | static analysis | ● active (amended) |
| ITEM-281 | static analysis | ● active |
| ITEM-286 | static analysis | ● active |
| ITEM-295 | static analysis | ● active |
| ITEM-296 | static analysis | ● active (amended) |
| ITEM-297 | static analysis | ● active |
| ITEM-298 | static analysis | ● active |
| ITEM-309 | static analysis | ● active (branch candidate) |
| ITEM-310 | static analysis | ● active (branch candidate) |
| ITEM-311 | static analysis | ● active (amended, branch candidate) |
| ITEM-315 | static analysis | ● active (amended, branch candidate) |
| ITEM-316 | static analysis | ● active (branch candidate) |
| ITEM-320 | static analysis | ● active (amended) |
| ITEM-321 | static analysis | ● active |
| ITEM-323 | static analysis | ● active |
| ITEM-259 | static analysis | ● active (amended) |
| ITEM-260 | static analysis | ● active |
| ITEM-261 | static analysis | ● active (amended) |
| ITEM-329 | static analysis | ● active |
| ITEM-341 | static analysis | ● active (amended) |
| ITEM-342 | static analysis | ● active |
| ITEM-349 | static analysis | ● active |
| ITEM-353 | static analysis | ● active (amended) |
| ITEM-354 | static analysis | ● active |
| ITEM-356 | static analysis | ● active |
| ITEM-362 | static analysis | ✔ promoted |
| ITEM-363 | static analysis | ✔ promoted |
| ITEM-364 | static analysis | ✔ promoted |
| ITEM-365 | static analysis | ✔ promoted |
| ITEM-366 | static analysis | ✔ promoted (amended) |
| ITEM-374 | static analysis | ✔ promoted |
| ITEM-386 | static analysis | ✔ promoted |
| ITEM-387 | static analysis | ✔ promoted |
| ITEM-394 | static analysis | ✔ promoted (amended, branch candidate) |
| ITEM-398 | static analysis | ● active (branch candidate) |
| ITEM-404 | static analysis | ● active (branch candidate) |
| ITEM-405 | static analysis | ● active (branch candidate, amended) |
| ITEM-406 | static analysis | ● active (branch candidate) |
| ITEM-410 | static analysis | ● active (branch candidate) |
| ITEM-423 | static analysis | ● active (branch candidate) |
| ITEM-438 | static analysis | ● active (branch candidate) |
| ITEM-468 | static analysis | ● active (branch candidate) |
| ITEM-469 | static analysis | ● active (branch candidate) |
| ITEM-498 | static analysis | ● active (branch candidate) |
| ITEM-499 | static analysis | ● active (branch candidate) |
| ITEM-508 | static analysis | ● active (branch candidate) |
| ITEM-518 | static analysis | ● active (branch candidate) |
| ITEM-519 | static analysis | ● active (branch candidate) |
| ITEM-546 | static analysis | ✔ promoted |
| ITEM-567 | static analysis | ● active |
| ITEM-570 | static analysis | ✔ promoted (branch candidate, amended) |
| ITEM-572 | static analysis | ● active (branch candidate) |
| ITEM-574 | static analysis | ✔ promoted (branch candidate) |

## Ledger magic

| ID | Method | Status |
|---|---|---|
| MAGIC-REACH-178 | static analysis | ● active (amended) |
| MAGIC-REACH-179 | static analysis | ● active (amended) |
| MAGIC-REACH-180 | static analysis | ● active |
| MAGIC-REACH-181 | static analysis | ● active |
| MAGIC-CONSUME-142 | static analysis | ✔ promoted |
| MAGIC-CONSUME-143 | static analysis | ✔ promoted |
| MAGIC-CONSUME-144 | static analysis | ✔ promoted (amended) |
| MAGIC-SPRAY-134 | static analysis | ● active |
| MAGIC-SPRAY-135 | static analysis | ● active (amended) |
| MAGIC-SPRAY-136 | static analysis | ● active (amended) |
| MAGIC-SPRAY-137 | mixed | ● active (amended) |
| MAGIC-SPELL-001 | static analysis | ● active |
| MAGIC-BOOK-002 | static analysis | ● active |
| MAGIC-CAST-003 | static analysis | ● active (partially retracted) |
| MAGIC-POWER-004 | static analysis | ● active (partially retracted) |
| MAGIC-DMG-005 | static analysis | ● active |
| MAGIC-RESIST-006 | static analysis | ● active (amended) |
| MAGIC-ITEM-007 | static analysis | ● active (amended, partially retracted) |
| MAGIC-SHAPE-008 | static analysis | ● active (amended, partially retracted) |
| MAGIC-EFFMODE-009 | static analysis | ● active |
| MAGIC-MIND-010 | static analysis | ● active |
| MAGIC-SPIRIT-011 | static analysis | ● active |
| MAGIC-AI-012 | static analysis | ● active |
| MAGIC-221 | static analysis | ● active (amended) |
| MAGIC-CEIL-013 | static analysis | ● active (amended, superseded) |
| MAGIC-ARM-014 | static analysis | ● active |
| MAGIC-EFFECT-015 | static analysis | ● active (amended) |
| MAGIC-ATTACH-016 | static analysis | ● active (amended, partially retracted, superseded) |
| MAGIC-TARGET-017 | static analysis | ● active (partially retracted) |
| MAGIC-TRAIN-018 | static analysis | ● active (amended, partially retracted) |
| MAGIC-SING-019 | static analysis | ● active (amended, partially retracted) |
| MAGIC-AUTOCAST-020 | static analysis | ● active |
| MAGIC-AUTOCAST-021 | static analysis | ● active (amended) |
| MAGIC-STAFF-022 | static analysis | ● active |
| MAGIC-SPELLHOP-023 | static analysis | ● active |
| MAGIC-ICON-024 | static analysis | ● active |
| MAGIC-ICON-025 | static analysis | ● active (partially retracted) |
| MAGIC-PIC-026 | static analysis | ● active |
| MAGIC-PIC-027 | static analysis | ● active (amended, superseded) |
| MAGIC-CAST-028 | static analysis | ● active (partially retracted) |
| MAGIC-CASTANIM-029 | static analysis | ● active |
| MAGIC-CASTTICK-030 | static analysis | ● active (partially retracted, amended) |
| MAGIC-BURST-031 | static analysis | ● active |
| MAGIC-SENDER-032 | static analysis | ● active |
| MAGIC-CASTSPAWN-033 | static analysis | ● active (amended, partially retracted) |
| MAGIC-BURSTLIFE-034 | static analysis | ● active (amended, partially retracted) |
| MAGIC-DELIVER-035 | static analysis | ● active |
| MAGIC-AREATICK-036 | static analysis | ● active (amended) |
| MAGIC-AREAPULSE-037 | static analysis | ● active (amended, partially retracted) |
| MAGIC-AREAAPPLY-038 | static analysis | ● active (amended, partially retracted) |
| MAGIC-AREACELL-039 | static analysis | ● active (amended, partially retracted) |
| MAGIC-MAPLAYER-040 | static analysis | ● active |
| MAGIC-AREAEND-041 | static analysis | ● active (amended, partially retracted) |
| MAGIC-WALLEARTH-042 | static analysis | ● active (amended) |
| MAGIC-AREATARGET-043 | static analysis | ● active (amended) |
| MAGIC-LIGHTDARK-044 | static analysis | ● active (amended) |
| MAGIC-WALLBLOCK-045 | static analysis | ● active |
| MAGIC-AREACOST-046 | static analysis | ● active |
| MAGIC-FIREDIV-047 | static analysis | ● active (amended, partially retracted) |
| MAGIC-RING-048 | static analysis | ✔ promoted (amended) |
| MAGIC-BOLTGATE-069 | static analysis | ✔ promoted |
| MAGIC-BOLTSHAPE-070 | mixed | ✔ promoted (partially retracted, superseded) |
| MAGIC-BOLTLIST-071 | static analysis | ✔ promoted (superseded) |
| MAGIC-BOLTSTILL-072 | static analysis | ✔ promoted (amended) |
| MAGIC-TRAIL-073 | static analysis | ✔ promoted |
| MAGIC-BOLTEND-074 | static analysis | ✔ promoted |
| MAGIC-AREADRAW-049 | static analysis | ● active (amended) |
| MAGIC-OVERLAY-050 | static analysis | ● active |
| MAGIC-OVERLAYART-051 | static analysis | ● active |
| MAGIC-CLOUDLIFE-052 | static analysis | ● active |
| MAGIC-CELLSET-053 | static analysis | ● active |
| MAGIC-AREARADIUS-054 | static analysis | ● active |
| MAGIC-LIGHTDRAW-055 | static analysis | ● active |
| MAGIC-LIGHTLEVEL-056 | static analysis | ● active |
| MAGIC-UNITLIGHT-057 | static analysis | ● active (amended, partially retracted) |
| MAGIC-WALLFIRE-058 | static analysis | ● active (amended) |
| MAGIC-MARK-059 | static analysis | ✔ promoted (amended) |
| MAGIC-MARK-060 | static analysis | ✔ promoted |
| MAGIC-MARK-061 | static analysis | ✔ promoted |
| MAGIC-PROT-062 | static analysis | ✔ promoted |
| MAGIC-SHIELD-063 | static analysis | ● active (superseded) |
| MAGIC-BLESS-064 | static analysis | ✔ promoted |
| MAGIC-CLOUD-065 | static analysis | ● active (partially retracted) |
| MAGIC-ACTOR-066 | static analysis | ✔ promoted (amended, superseded) |
| MAGIC-ACTGATE-079 | static analysis | ● active (amended) |
| MAGIC-ACTKEY-080 | static analysis | ● active |
| MAGIC-MASKREAD-081 | static analysis | ● active |
| MAGIC-AIBIT-082 | static analysis | ● active |
| MAGIC-EFFLOOK-083 | static analysis | ● active |
| MAGIC-STONEDRAW-084 | static analysis | ● active (amended) |
| MAGIC-INVISOWN-085 | static analysis | ● active (amended, partially retracted) |
| MAGIC-089 | static analysis | ✔ promoted (amended) |
| MAGIC-090 | mixed | ✔ promoted (partially retracted) |
| MAGIC-091 | mixed | ✔ promoted |
| MAGIC-092 | mixed | ● active (amended, partially retracted) |
| MAGIC-093 | mixed | ✔ promoted |
| MAGIC-ITEMTRAIN-116 | static analysis | ● active (partially retracted) |
| MAGIC-ITEMKILL-117 | static analysis | ● active (amended, partially retracted) |
| MAGIC-ATTRGATE-118 | mixed | ● active |
| MAGIC-CADENCE-126 | static analysis | ● active |
| MAGIC-CADENCE-127 | static analysis | ● active |
| MAGIC-CLOUDCLOCK-154 | static analysis | ✔ promoted |
| MAGIC-CLOUDOWNER-155 | static analysis | ✔ promoted |
| MAGIC-CLOUDVISIT-156 | static analysis | ✔ promoted |
| MAGIC-POISONINPUT-157 | static analysis | ✔ promoted |
| MAGIC-POISONREFRESH-158 | static analysis | ✔ promoted |
| MAGIC-POISONPHASE-159 | static analysis | ✔ promoted |
| MAGIC-FIREPOISON-160 | static analysis | ✔ promoted |
| MAGIC-AREASOURCE-161 | static analysis | ✔ promoted (amended) |
| MAGIC-AREAOVERLAP-162 | mixed | ✔ promoted |
| MAGIC-CLOUDEND-163 | static analysis | ✔ promoted |
| MAGIC-DELIVERY-170 | static analysis | ● active |
| MAGIC-CASTCLOCK-171 | static analysis | ● active (amended) |
| MAGIC-TELEPORT-174 | static analysis | ● active (amended) |
| MAGIC-TARGETID-182 | static analysis | ● active (amended) |
| MAGIC-TICKGATE-183 | static analysis | ● active (partially retracted) |
| MAGIC-SIBLINGREF-184 | static analysis | ● active |
| MAGIC-187 | static analysis | ● active (amended) |
| MAGIC-188 | static analysis | ● active |
| MAGIC-189 | static analysis | ● active |
| MAGIC-190 | static analysis | ● active |
| MAGIC-197 | static analysis | ● active (amended) |
| MAGIC-202 | static analysis | ● active (amended) |
| MAGIC-209 | static analysis | ● active |
| MAGIC-213 | static analysis | ● active |
| MAGIC-214 | static analysis | ● active |
| MAGIC-215 | static analysis | ● active |
| MAGIC-216 | static analysis | ● active |
| MAGIC-217 | static analysis | ● active |
| MAGIC-219 | static analysis | ● active |
| MAGIC-236 | static analysis | ● active |
| MAGIC-225 | static analysis | ✔ promoted |
| MAGIC-235 | static analysis | ● active (amended) |
| MAGIC-237 | static analysis | ✔ promoted (amended) |
| MAGIC-238 | static analysis | ✔ promoted (amended) |
| MAGIC-239 | static analysis | ✔ promoted (amended) |
| MAGIC-240 | static analysis | ✔ promoted (amended) |
| MAGIC-245 | static analysis | ● active (amended) |
| MAGIC-246 | static analysis | ● active |
| MAGIC-247 | mixed | ● active |
| MAGIC-241 | static analysis | ● active (amended) |
| MAGIC-242 | static analysis | ● active (amended) |
| MAGIC-243 | static analysis | ● active |
| MAGIC-249 | static analysis | ● active (amended) |
| MAGIC-250 | static analysis | ● active |
| MAGIC-251 | static analysis | ● active (amended) |
| MAGIC-252 | static analysis | ● active |
| MAGIC-253 | static analysis | ✔ promoted (amended) |
| MAGIC-261 | static analysis | ● active (amended) |
| MAGIC-262 | static analysis | ● active |
| MAGIC-263 | static analysis | ● active (amended) |
| MAGIC-264 | mixed | ● active |
| MAGIC-265 | static analysis | ● active (amended) |
| MAGIC-266 | static analysis | ● active |
| MAGIC-267 | static analysis | ● active (amended) |
| MAGIC-269 | static analysis | ● active (amended) |
| MAGIC-270 | static analysis | ● active |
| MAGIC-271 | static analysis | ● active |
| MAGIC-272 | static analysis | ● active (amended, partially retracted) |
| MAGIC-273 | static analysis | ● active (amended, partially retracted) |
| MAGIC-274 | static analysis | ● active (amended) |
| MAGIC-275 | static analysis | ✔ promoted |
| MAGIC-276 | static analysis | ✔ promoted |
| MAGIC-277 | static analysis | ✔ promoted |
| MAGIC-278 | static analysis | ✔ promoted |
| MAGIC-279 | static analysis | ✔ promoted (amended) |
| MAGIC-280 | static analysis | ✔ promoted |
| MAGIC-281 | static analysis | ✔ promoted (partially retracted) |
| MAGIC-282 | static analysis | ✔ promoted |
| MAGIC-283 | static analysis | ✔ promoted (amended) |
| MAGIC-284 | static analysis | ✔ promoted |
| MAGIC-285 | static analysis | ✔ promoted |
| MAGIC-286 | static analysis | ✔ promoted |
| MAGIC-287 | static analysis | ✔ promoted |
| MAGIC-288 | static analysis | ✔ promoted (amended) |
| MAGIC-289 | static analysis | ✔ promoted (partially retracted) |
| MAGIC-293 | static analysis | ✔ promoted (amended) |
| MAGIC-294 | static analysis | ✔ promoted |
| MAGIC-295 | mixed | ✔ promoted |
| MAGIC-297 | static analysis | ● active (branch candidate) |
| MAGIC-298 | static analysis | ● active (branch candidate) |
| MAGIC-300 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-301 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-302 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-303 | mixed | ✔ promoted (branch candidate, amended) |
| MAGIC-304 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-305 | mixed | ✔ promoted (branch candidate) |
| MAGIC-306 | observation | ✔ promoted (branch candidate) |
| MAGIC-307 | observation | ✔ promoted (branch candidate) |
| MAGIC-308 | observation | ✔ promoted (branch candidate) |
| MAGIC-309 | observation | ✔ promoted (branch candidate) |
| MAGIC-310 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-311 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-312 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-316 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-317 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-318 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-323 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-324 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-328 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-320 | static analysis | ● active (amended) |
| MAGIC-321 | static analysis | ● active |
| MAGIC-322 | static analysis | ● active |
| MAGIC-340 | static analysis | ● active (amended) |
| MAGIC-341 | static analysis | ● active (amended) |
| MAGIC-348 | static analysis | ● active (amended) |
| MAGIC-TELEPORT-356 | static analysis | ● active (branch candidate, amended) |
| MAGIC-TELEPORT-357 | static analysis | ● active (branch candidate) |
| MAGIC-TELEPORT-358 | static analysis | ● active (branch candidate) |
| MAGIC-TELEPORT-359 | static analysis | ● active (branch candidate, amended) |
| MAGIC-TELEPORT-360 | static analysis | ● active (branch candidate, amended) |
| MAGIC-TELEPORT-364 | static analysis | ● active (branch candidate) |
| MAGIC-TELEPORT-365 | static analysis | ● active (branch candidate) |
| MAGIC-TELEPORT-366 | static analysis | ● active (branch candidate, amended) |
| MAGIC-TELEPORT-370 | static analysis | ● active (branch candidate) |
| MAGIC-TELEPORT-371 | static analysis | ● active (branch candidate) |
| MAGIC-376 | static analysis | ● active (branch candidate) |
| MAGIC-377 | static analysis | ● active (branch candidate) |
| MAGIC-378 | static analysis | ● active (amended, branch candidate) |
| MAGIC-528 | static analysis | ● active |
| MAGIC-529 | static analysis | ● active (amended) |
| MAGIC-530 | static analysis | ● active (amended) |
| MAGIC-531 | static analysis | ● active |
| MAGIC-379 | static analysis | ● active (branch candidate) |
| MAGIC-397 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-398 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-399 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-400 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-403 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-404 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-405 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-406 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-407 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-409 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-410 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-411 | mixed | ✔ promoted (branch candidate) |
| MAGIC-413 | static analysis | ✔ promoted (amended) |
| MAGIC-417 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-420 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-421 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-422 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-424 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-426 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-428 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-429 | mixed | ✔ promoted (branch candidate) |
| MAGIC-430 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-433 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-434 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-435 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-437 | mixed | ✔ promoted (branch candidate) |
| MAGIC-438 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-449 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-450 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-451 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-453 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-454 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-455 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-441 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-442 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-443 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-444 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-445 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-446 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-473 | static analysis | ● active (amended) |
| MAGIC-474 | static analysis | ● active |
| MAGIC-475 | static analysis | ● active |
| MAGIC-476 | static analysis | ● active (amended) |
| MAGIC-481 | static analysis | ● active (amended) |
| MAGIC-482 | static analysis | ● active |
| MAGIC-483 | static analysis | ● active |
| MAGIC-484 | static analysis | ● active (amended) |
| MAGIC-485 | static analysis | ● active (amended) |
| MAGIC-486 | static analysis | ● active |
| MAGIC-487 | static analysis | ● active |
| MAGIC-488 | static analysis | ● active |
| MAGIC-489 | static analysis | ● active |
| MAGIC-490 | static analysis | ● active |
| MAGIC-501 | static analysis | ● active (amended) |
| MAGIC-502 | static analysis | ● active |
| MAGIC-516 | static analysis | ● active (amended) |
| MAGIC-517 | static analysis | ● active |
| MAGIC-538 | static analysis | ● active |
| MAGIC-539 | static analysis | ● active (amended) |
| MAGIC-540 | static analysis | ● active |
| MAGIC-541 | static analysis | ● active (amended) |
| MAGIC-660 | static analysis | ● active (amended) |
| MAGIC-463 | static analysis | ● active (amended) |
| MAGIC-464 | static analysis | ● active (amended) |
| MAGIC-465 | static analysis | ● active (amended) |
| MAGIC-568 | static analysis | ● active |
| MAGIC-569 | static analysis | ● active (amended) |
| MAGIC-570 | static analysis | ● active (amended) |
| MAGIC-571 | static analysis | ● active |
| MAGIC-572 | static analysis | ● active |
| MAGIC-573 | static analysis | ● active (amended) |
| MAGIC-608 | static analysis | ● active (branch candidate) |
| MAGIC-616 | static analysis | ● active (branch candidate) |
| MAGIC-617 | static analysis | ● active (branch candidate) |
| MAGIC-622 | static analysis | ● active (branch candidate) |
| MAGIC-629 | static analysis | ● active (amended) |
| MAGIC-637 | static analysis | ● active |
| MAGIC-638 | static analysis | ● active |
| MAGIC-639 | static analysis | ● active |
| MAGIC-640 | static analysis | ● active |
| MAGIC-633 | static analysis | ● active |
| MAGIC-574 | static analysis | ● active |
| MAGIC-643 | static analysis | ● active |
| MAGIC-644 | static analysis | ● active |
| MAGIC-645 | static analysis | ● active |
| MAGIC-653 | static analysis | ● active |
| MAGIC-657 | static analysis | ● active (amended) |
| MAGIC-658 | static analysis | ● active |
| MAGIC-659 | static analysis | ● active |
| MAGIC-682 | static analysis | ● active (amended) |
| MAGIC-692 | static analysis | ● active |
| MAGIC-693 | static analysis | ● active |
| MAGIC-694 | static analysis | ● active (amended) |
| MAGIC-695 | static analysis | ● active |
| MAGIC-702 | static analysis | ● active (amended) |
| MAGIC-703 | static analysis | ● active |
| MAGIC-704 | static analysis | ● active (amended) |
| MAGIC-712 | static analysis | ● active |
| MAGIC-713 | static analysis | ● active |
| MAGIC-714 | static analysis | ● active |
| MAGIC-723 | static analysis | ● active (amended) |
| MAGIC-724 | static analysis | ● active |
| MAGIC-725 | static analysis | ● active |
| MAGIC-722 | static analysis | ● active |
| MAGIC-726 | static analysis | ● active |
| MAGIC-727 | static analysis | ● active |
| MAGIC-728 | static analysis | ● active |
| MAGIC-730 | static analysis | ● active (amended) |
| MAGIC-736 | static analysis | ● active |
| MAGIC-737 | static analysis | ● active |
| MAGIC-738 | static analysis | ● active (amended) |
| MAGIC-798 | static analysis | ● active |
| MAGIC-818 | static analysis | ● active |
| MAGIC-758 | static analysis | ● active |
| MAGIC-808 | static analysis | ● active (amended) |
| MAGIC-809 | static analysis | ● active (amended) |
| MAGIC-852 | static analysis | ✔ promoted |
| MAGIC-853 | static analysis | ✔ promoted |
| MAGIC-854 | static analysis | ✔ promoted |
| MAGIC-842 | static analysis | ● active (branch candidate) |
| MAGIC-838 | mixed | ✔ promoted |
| MAGIC-839 | static analysis | ✔ promoted |
| MAGIC-862 | static analysis | ● active (amended) |
| MAGIC-863 | static analysis | ● active (amended) |
| MAGIC-872 | static analysis | ✔ promoted |
| MAGIC-873 | static analysis | ✔ promoted |
| MAGIC-884 | static analysis | ✔ promoted |
| MAGIC-885 | static analysis | ✔ promoted |
| MAGIC-886 | static analysis | ✔ promoted (amended) |
| MAGIC-896 | static analysis | ✔ promoted |
| MAGIC-897 | static analysis | ✔ promoted |
| MAGIC-898 | static analysis | ✔ promoted |
| MAGIC-899 | static analysis | ✔ promoted |
| MAGIC-900 | static analysis | ✔ promoted |
| MAGIC-901 | static analysis | ✔ promoted (amended) |
| MAGIC-902 | static analysis | ✔ promoted |
| MAGIC-908 | static analysis | ✔ promoted |
| MAGIC-909 | static analysis | ✔ promoted (amended) |
| MAGIC-922 | static analysis | ✔ promoted (amended) |
| MAGIC-923 | static analysis | ✔ promoted |
| MAGIC-938 | static analysis | ● active (branch candidate) |
| MAGIC-939 | static analysis | ● active (branch candidate) |
| MAGIC-940 | static analysis | ● active (branch candidate) |
| MAGIC-916 | static analysis | ✔ promoted (amended) |
| MAGIC-914 | static analysis | ✔ promoted |
| MAGIC-917 | mixed | ✔ promoted (amended) |
| MAGIC-942 | static analysis | ● active (branch candidate) |
| MAGIC-948 | static analysis | ✔ promoted (branch candidate, amended) |
| MAGIC-949 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-962 | static analysis | ● active (branch candidate) |
| MAGIC-968 | static analysis | ● active (amended, branch candidate) |
| MAGIC-972 | static analysis | ● active (branch candidate, amended) |
| MAGIC-992 | static analysis | ● active (branch candidate) |
| MAGIC-997 | static analysis | ● active (branch candidate) |
| MAGIC-1077 | static analysis | ● active (branch candidate) |
| MAGIC-1078 | static analysis | ● active (branch candidate) |
| MAGIC-1099 | static analysis | ✔ promoted |
| MAGIC-1100 | static analysis | ✔ promoted (amended) |
| MAGIC-1109 | static analysis | ✔ promoted |
| MAGIC-1138 | mixed | ● active |
| MAGIC-1139 | static analysis | ● active |
| MAGIC-1147 | static analysis | ● active (branch candidate, amended) |
| MAGIC-1150 | static analysis | ✔ promoted (amended, branch candidate) |
| MAGIC-1154 | static analysis | ● active (branch candidate) |
| MAGIC-1163 | static analysis | ✔ promoted (branch candidate) |
| MAGIC-1164 | mixed | ✔ promoted (branch candidate) |

## Ledger menu

| ID | Method | Status |
|---|---|---|
| MENU-COMBAT-017 | static analysis | ● active (partially retracted) |
| MENU-COMBAT-018 | mixed | ● active |
| MENU-COMBAT-019 | mixed | ● active |
| MENU-ASSET-001 | static analysis | ✔ promoted |
| MENU-ASSET-002 | static analysis | ✔ promoted |
| MENU-MASK-003 | static analysis | ✔ promoted |
| MENU-MASK-004 | static analysis | ✔ promoted |
| MENU-GEOM-005 | static analysis | ✔ promoted |
| MENU-GEOM-006 | mixed | ✔ promoted |
| MENU-STATE-007 | static analysis | ● active |
| MENU-STRTAB-008 | static analysis | ● active |
| MENU-DOC-009 | static analysis | ● active (amended) |
| MENU-ESC-010 | static analysis | ✔ promoted (partially retracted, amended) |
| MENU-ITEM-011 | static analysis | ✔ promoted |
| MENU-ITEM-012 | static analysis | ✔ promoted (amended, partially retracted) |
| MENU-KEY-013 | static analysis | ✔ promoted |
| MENU-ART-014 | static analysis | ✔ promoted (amended) |
| MENU-STOP-015 | static analysis | ● active (amended) |
| MENU-INPUT-016 | static analysis | ● active (partially retracted) |
| MENU-CURSOR-046 | static analysis | ● active |
| MENU-051 | static analysis | ● active (amended) |
| MENU-052 | static analysis | ● active (amended) |
| MENU-053 | static analysis | ● active (amended) |
| MENU-054 | static analysis | ● active (amended) |
| MENU-055 | static analysis | ● active (amended) |
| MENU-056 | static analysis | ● active (amended) |
| MENU-057 | static analysis | ● active |
| MENU-058 | static analysis | ● active |
| MENU-059 | static analysis | ● active |
| MENU-060 | static analysis | ● active (amended) |
| MENU-061 | static analysis | ● active (amended) |
| MENU-062 | static analysis | ● active (amended) |
| MENU-063 | static analysis | ● active (amended) |
| MENU-064 | static analysis | ● active |
| MENU-065 | static analysis | ● active |
| MENU-066 | static analysis | ● active (amended) |
| MENU-067 | static analysis | ● active |
| MENU-068 | static analysis | ● active (amended) |
| MENU-069 | static analysis | ● active |
| MENU-096 | static analysis | ● active (partially retracted) |
| MENU-070 | static analysis | ● active |
| MENU-071 | static analysis | ● active |
| MENU-072 | static analysis | ● active (amended) |
| MENU-073 | static analysis | ● active (amended) |
| MENU-074 | static analysis | ● active (amended) |
| MENU-075 | static analysis | ● active (amended) |
| MENU-076 | static analysis | ● active (partially retracted, amended) |
| MENU-077 | static analysis | ● active |
| MENU-078 | static analysis | ● active (amended) |
| MENU-079 | static analysis | ● active |
| MENU-080 | static analysis | ● active |
| MENU-081 | static analysis | ● active (amended) |
| MENU-082 | static analysis | ● active (amended) |
| MENU-083 | static analysis | ● active |
| MENU-084 | static analysis | ● active |
| MENU-085 | static analysis | ● active |
| MENU-086 | static analysis | ✔ promoted (branch candidate) |
| MENU-087 | static analysis | ✔ promoted (branch candidate) |
| MENU-088 | static analysis | ✔ promoted (amended, partially retracted, branch candidate) |
| MENU-089 | static analysis | ✔ promoted (branch candidate) |
| MENU-090 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-091 | static analysis | ✔ promoted (branch candidate) |
| MENU-092 | static analysis | ✔ promoted (amended, partially retracted, branch candidate) |
| MENU-093 | static analysis | ✔ promoted (branch candidate) |
| MENU-094 | static analysis | ✔ promoted (branch candidate) |
| MENU-095 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-099 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-100 | static analysis | ✔ promoted (branch candidate) |
| MENU-101 | static analysis | ✔ promoted (branch candidate) |
| MENU-102 | static analysis | ✔ promoted (branch candidate) |
| MENU-103 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-104 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-105 | static analysis | ✔ promoted (branch candidate) |
| MENU-106 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-107 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-108 | static analysis | ✔ promoted (branch candidate) |
| MENU-109 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-110 | static analysis | ✔ promoted (branch candidate) |
| MENU-111 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-112 | static analysis | ✔ promoted (branch candidate) |
| MENU-113 | static analysis | ✔ promoted (branch candidate) |
| MENU-114 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-115 | static analysis | ✔ promoted (branch candidate) |
| MENU-116 | static analysis | ✔ promoted (branch candidate) |
| MENU-117 | static analysis | ✔ promoted (branch candidate) |
| MENU-118 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-119 | mixed | ✔ promoted (branch candidate, amended) |
| MENU-120 | static analysis | ✔ promoted (branch candidate) |
| MENU-121 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-122 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-123 | static analysis | ✔ promoted (branch candidate) |
| MENU-124 | static analysis | ✔ promoted (branch candidate) |
| MENU-125 | static analysis | ✔ promoted (branch candidate) |
| MENU-126 | static analysis | ✔ promoted (branch candidate) |
| MENU-127 | static analysis | ✔ promoted (branch candidate) |
| MENU-128 | static analysis | ✔ promoted (branch candidate) |
| MENU-129 | mixed | ✔ promoted (branch candidate) |
| MENU-135 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-136 | static analysis | ✔ promoted (branch candidate) |
| MENU-137 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-138 | static analysis | ✔ promoted (branch candidate) |
| MENU-139 | static analysis | ✔ promoted (amended, branch candidate) |
| MENU-143 | static analysis | ✔ promoted (branch candidate) |
| MENU-144 | static analysis | ✔ promoted (branch candidate, amended) |
| MENU-145 | static analysis | ✔ promoted (branch candidate) |
| MENU-146 | static analysis | ✔ promoted (branch candidate) |
| MENU-147 | static analysis | ● active (branch candidate, amended) |
| MENU-148 | static analysis | ● active (amended, branch candidate) |
| MENU-149 | static analysis | ● active (amended, branch candidate) |
| MENU-150 | static analysis | ● active (branch candidate) |
| MENU-151 | static analysis | ● active (amended, branch candidate) |
| MENU-152 | static analysis | ● active (amended, branch candidate) |
| MENU-CAST-153 | static analysis | ● active (branch candidate) |
| MENU-CREATELINE-159 | static analysis | ● active (branch candidate) |
| MENU-ROUTE-162 | mixed | ● active |
| MENU-ROUTE-163 | mixed | ● active |
| MENU-ROUTE-164 | mixed | ● active (amended) |
| MENU-ROUTE-165 | mixed | ● active |
| MENU-ROUTE-166 | static analysis | ● active (amended) |
| MENU-191 | static analysis | ● active |
| MENU-192 | static analysis | ● active |
| MENU-168 | static analysis | ● active (branch candidate, amended) |
| MENU-169 | static analysis | ● active (branch candidate) |
| MENU-170 | static analysis | ● active (branch candidate, amended) |
| MENU-171 | static analysis | ● active (branch candidate, amended) |
| MENU-172 | static analysis | ● active (branch candidate) |
| MENU-205 | static analysis | ● active (branch candidate) |
| MENU-206 | static analysis | ● active (branch candidate) |
| MENU-207 | static analysis | ● active (branch candidate) |
| MENU-208 | static analysis | ● active (branch candidate) |
| MENU-215 | static analysis | ● active (amended, branch candidate) |
| MENU-209 | static analysis | ● active (branch candidate) |
| MENU-195 | static analysis | ● active (amended, branch candidate) |
| MENU-176 | static analysis | ● active (amended) |
| MENU-177 | static analysis | ● active (amended) |
| MENU-178 | static analysis | ● active |
| MENU-179 | static analysis | ● active |
| MENU-180 | static analysis | ● active |
| MENU-221 | static analysis | ● active (amended) |
| MENU-233 | static analysis | ● active (amended) |
| MENU-234 | static analysis | ● active |
| MENU-304 | static analysis | ● active |
| MENU-305 | static analysis | ● active |
| MENU-306 | static analysis | ● active |
| MENU-307 | static analysis | ● active |
| MENU-308 | static analysis | ● active |
| MENU-268 | static analysis | ● active |
| MENU-269 | static analysis | ● active |
| MENU-270 | static analysis | ● active |
| MENU-271 | static analysis | ● active (amended, partially retracted) |
| MENU-272 | static analysis | ● active |
| MENU-273 | static analysis | ● active |
| MENU-256 | static analysis | ● active |
| MENU-400 | static analysis | ● active |
| MENU-401 | static analysis | ● active |
| MENU-376 | static analysis | ● active |
| MENU-340 | static analysis | ● active (amended) |
| MENU-341 | static analysis | ● active |
| MENU-342 | static analysis | ● active (amended) |
| MENU-343 | static analysis | ● active |
| MENU-344 | static analysis | ● active (amended) |
| MENU-345 | static analysis | ● active (amended) |
| MENU-346 | static analysis | ● active (amended) |
| MENU-364 | static analysis | ● active (amended) |
| MENU-365 | static analysis | ● active |
| MENU-366 | static analysis | ● active |
| MENU-367 | static analysis | ● active |
| MENU-368 | static analysis | ● active (amended) |
| MENU-369 | static analysis | ● active |
| MENU-370 | static analysis | ● active (amended) |
| MENU-236 | static analysis | ● active |
| MENU-237 | static analysis | ● active |
| MENU-238 | static analysis | ● active (amended) |
| MENU-239 | static analysis | ● active |
| MENU-240 | static analysis | ● active |
| MENU-241 | static analysis | ● active |
| MENU-242 | static analysis | ● active |
| MENU-243 | static analysis | ● active |
| MENU-280 | static analysis | ● active |
| MENU-281 | static analysis | ● active |
| MENU-282 | static analysis | ● active |
| MENU-283 | static analysis | ● active |
| MENU-316 | static analysis | ● active (amended) |
| MENU-317 | static analysis | ● active (amended) |
| MENU-318 | static analysis | ● active (amended) |
| MENU-319 | static analysis | ● active |
| MENU-320 | static analysis | ● active (amended) |
| MENU-321 | static analysis | ● active (amended) |
| MENU-322 | static analysis | ● active (amended) |
| MENU-424 | static analysis | ✔ promoted |
| MENU-425 | static analysis | ✔ promoted |
| MENU-426 | static analysis | ✔ promoted (amended) |
| MENU-427 | mixed | ✔ promoted |
| MENU-428 | static analysis | ✔ promoted |
| MENU-429 | static analysis | ✔ promoted |
| MENU-430 | mixed | ✔ promoted |
| MENU-431 | static analysis | ✔ promoted |
| MENU-432 | mixed | ✔ promoted |
| MENU-433 | mixed | ✔ promoted |
| MENU-434 | mixed | ✔ promoted |
| MENU-388 | static analysis | ● active (amended) |
| MENU-389 | static analysis | ● active |
| MENU-390 | static analysis | ● active |
| MENU-391 | static analysis | ● active (amended) |
| MENU-412 | static analysis | ✔ promoted |
| MENU-436 | static analysis | ● active (amended) |
| MENU-437 | static analysis | ● active |
| MENU-438 | static analysis | ● active (amended) |
| MENU-435 | mixed | ✔ promoted |
| MENU-460 | static analysis | ✔ promoted (amended) |
| MENU-472 | static analysis | ✔ promoted |
| MENU-473 | static analysis | ✔ promoted |
| MENU-474 | static analysis | ✔ promoted |
| MENU-475 | static analysis | ✔ promoted |
| MENU-476 | static analysis | ✔ promoted |
| MENU-477 | static analysis | ✔ promoted |
| MENU-478 | static analysis | ✔ promoted |
| MENU-496 | static analysis | ✔ promoted |
| MENU-497 | static analysis | ✔ promoted |
| MENU-498 | static analysis | ✔ promoted |
| MENU-499 | static analysis | ✔ promoted |
| MENU-500 | static analysis | ✔ promoted |
| MENU-501 | static analysis | ✔ promoted |
| MENU-502 | mixed | ✔ promoted |
| MENU-503 | static analysis | ✔ promoted |
| MENU-504 | static analysis | ✔ promoted |
| MENU-505 | static analysis | ✔ promoted (amended, partially retracted) |
| MENU-506 | static analysis | ✔ promoted (amended) |
| MENU-507 | static analysis | ✔ promoted |
| MENU-484 | static analysis | ✔ promoted (amended) |
| MENU-485 | static analysis | ✔ promoted (partially retracted) |
| MENU-486 | static analysis | ✔ promoted |
| MENU-487 | static analysis | ✔ promoted |
| MENU-488 | static analysis | ✔ promoted |
| MENU-489 | static analysis | ✔ promoted |
| MENU-508 | static analysis | ✔ promoted |
| MENU-509 | static analysis | ✔ promoted |
| MENU-516 | static analysis | ✔ promoted (amended) |
| MENU-517 | static analysis | ✔ promoted (amended) |
| MENU-550 | static analysis | ✔ promoted |
| MENU-551 | static analysis | ✔ promoted |
| MENU-552 | static analysis | ✔ promoted |
| MENU-553 | static analysis | ✔ promoted (amended) |
| MENU-554 | static analysis | ✔ promoted |
| MENU-555 | static analysis | ✔ promoted (amended) |
| MENU-556 | static analysis | ✔ promoted (amended) |
| MENU-557 | static analysis | ✔ promoted (amended) |
| MENU-558 | static analysis | ✔ promoted (amended) |
| MENU-559 | static analysis | ✔ promoted (amended) |
| MENU-542 | static analysis | ● active |
| MENU-543 | static analysis | ● active (amended) |
| MENU-544 | static analysis | ● active (amended) |
| MENU-545 | static analysis | ● active |
| MENU-546 | static analysis | ● active (amended) |
| MENU-532 | static analysis | ● active (amended) |
| MENU-533 | static analysis | ● active |
| MENU-534 | static analysis | ● active |
| MENU-564 | static analysis | ✔ promoted (amended) |
| MENU-565 | static analysis | ✔ promoted (amended) |
| MENU-566 | static analysis | ✔ promoted |
| MENU-524 | static analysis | ✔ promoted (amended) |
| MENU-525 | mixed | ✔ promoted (amended) |
| MENU-526 | mixed | ✔ promoted |
| MENU-580 | static analysis | ● active (branch candidate) |
| MENU-581 | static analysis | ● active (amended, branch candidate) |
| MENU-582 | static analysis | ● active (amended, branch candidate) |
| MENU-583 | static analysis | ● active (branch candidate, amended) |
| MENU-584 | static analysis | ● active (branch candidate) |
| MENU-585 | static analysis | ● active (branch candidate) |
| MENU-586 | static analysis | ● active (branch candidate) |
| MENU-587 | static analysis | ● active (branch candidate, amended) |
| MENU-588 | static analysis | ● active (branch candidate) |
| MENU-589 | static analysis | ● active (branch candidate) |
| MENU-590 | static analysis | ● active (branch candidate) |
| MENU-591 | static analysis | ● active (branch candidate) |
| MENU-592 | static analysis | ● active (branch candidate, amended) |
| MENU-593 | static analysis | ● active (branch candidate) |
| MENU-594 | static analysis | ● active (branch candidate) |
| MENU-599 | static analysis | ● active (branch candidate) |
| MENU-600 | static analysis | ● active (amended, branch candidate) |
| MENU-601 | static analysis | ● active (branch candidate) |
| MENU-602 | static analysis | ● active (branch candidate) |
| MENU-603 | static analysis | ● active (branch candidate) |
| MENU-604 | static analysis | ● active (branch candidate) |
| MENU-605 | static analysis | ● active (branch candidate, amended) |
| MENU-606 | static analysis | ● active (branch candidate) |
| MENU-607 | static analysis | ● active (branch candidate) |
| MENU-614 | static analysis | ● active (branch candidate) |
| MENU-615 | static analysis | ● active (amended, branch candidate) |
| MENU-616 | static analysis | ● active (amended, branch candidate) |
| MENU-617 | static analysis | ● active (branch candidate, amended) |
| MENU-624 | static analysis | ● active (branch candidate) |
| MENU-625 | static analysis | ● active (amended, branch candidate) |
| MENU-626 | static analysis | ● active (branch candidate) |
| MENU-634 | static analysis | ● active (branch candidate) |
| MENU-635 | static analysis | ● active (branch candidate) |
| MENU-636 | static analysis | ● active (branch candidate, amended) |
| MENU-644 | static analysis | ● active (branch candidate) |
| MENU-645 | static analysis | ● active (branch candidate) |
| MENU-639 | static analysis | ● active (branch candidate) |
| MENU-640 | static analysis | ● active (branch candidate) |
| MENU-654 | static analysis | ● active (branch candidate) |
| MENU-655 | static analysis | ● active (branch candidate) |
| MENU-656 | static analysis | ● active (branch candidate) |
| MENU-664 | static analysis | ● active (branch candidate) |
| MENU-679 | static analysis | ● active (branch candidate) |
| MENU-680 | static analysis | ● active (branch candidate) |
| MENU-681 | static analysis | ● active (branch candidate, amended) |
| MENU-674 | static analysis | ● active (branch candidate) |
| MENU-675 | static analysis | ● active (branch candidate) |
| MENU-676 | static analysis | ● active (branch candidate, amended) |
| MENU-677 | static analysis | ● active (amended, branch candidate) |
| MENU-678 | static analysis | ● active (branch candidate) |
| MENU-694 | static analysis | ● active (branch candidate) |
| MENU-695 | static analysis | ● active (branch candidate) |
| MENU-689 | static analysis | ● active (branch candidate, amended) |
| MENU-690 | static analysis | ● active (branch candidate) |
| MENU-691 | static analysis | ● active (branch candidate) |
| MENU-692 | static analysis | ● active (branch candidate) |
| MENU-693 | static analysis | ● active (branch candidate) |
| MENU-704 | static analysis | ● active (branch candidate) |
| MENU-705 | static analysis | ● active (branch candidate) |
| MENU-706 | static analysis | ● active (branch candidate) |
| MENU-699 | static analysis | ● active |
| MENU-700 | static analysis | ● active |
| MENU-701 | static analysis | ● active |
| MENU-703 | static analysis | ● active |
| MENU-729 | static analysis | ✔ promoted |
| MENU-730 | static analysis | ✔ promoted |
| MENU-731 | static analysis | ✔ promoted (amended) |
| MENU-748 | static analysis | ✔ promoted |
| MENU-749 | static analysis | ✔ promoted |
| MENU-770 | static analysis | ● active (branch candidate) |
| MENU-772 | static analysis | ● active (branch candidate) |
| MENU-774 | static analysis | ✔ promoted (branch candidate) |

## Ledger mission

| ID | Method | Status |
|---|---|---|
| MISSION-MSGLINE-056 | static analysis | ● active |
| MISSION-MSGLINE-057 | static analysis | ● active |
| MISSION-MSGPOST-058 | static analysis | ● active |
| MISSION-SCATTER-053 | static analysis | ✔ promoted (amended) |
| MISSION-DEFEAT-045 | static analysis | ● active |
| MISSION-DEFEAT-046 | static analysis | ● active (amended) |
| MISSION-START-001 | static analysis | ● active (amended, partially retracted, superseded) |
| MISSION-DROP-002 | static analysis | ● active (amended, superseded) |
| MISSION-WIN-003 | mixed | ● active (amended, partially retracted) |
| MISSION-VIP-004 | static analysis | ● active (amended, partially retracted) |
| MISSION-TEXT-005 | static analysis | ● active |
| MISSION-ARM-006 | static analysis | ● active |
| MISSION-DEF-007 | static analysis | ● active (amended) |
| MISSION-SLOT-008 | static analysis | ● active |
| MISSION-M10-009 | mixed | ● active |
| MISSION-TYP-010 | mixed | ● active (amended, partially retracted) |
| MISSION-DROP-011 | static analysis | ● active (amended) |
| MISSION-SEAT-012 | static analysis | ● active (amended, partially retracted) |
| MISSION-END-013 | static analysis | ● active (partially retracted, amended) |
| MISSION-LATCH-014 | static analysis | ● active (amended) |
| MISSION-PATH-015 | static analysis | ● active (partially retracted, amended) |
| MISSION-STOP-016 | static analysis | ● active (partially retracted, amended) |
| MISSION-ROOT-017 | mixed | ● active (amended, partially retracted) |
| MISSION-VIP-018 | mixed | ● active |
| MISSION-VIEW-019 | static analysis | ● active |
| MISSION-VIEW-020 | static analysis | ● active |
| MISSION-DOC-021 | static analysis | ● active (amended) |
| MISSION-MONEY-022 | static analysis | ✔ promoted (amended) |
| MISSION-DOC-023 | static analysis | ✔ promoted |
| MISSION-M30-024 | mixed | ● active (amended) |
| MISSION-LOSE-025 | static analysis | ● active (amended) |
| MISSION-CURE-026 | mixed | ● active (amended) |
| MISSION-PAIR-027 | mixed | ● active |
| MISSION-TYP-028 | mixed | ● active |
| MISSION-VICTORY-029 | mixed | ● active (amended) |
| MISSION-VICTORY-030 | static analysis | ● active |
| MISSION-VICTORY-031 | mixed | ● active |
| MISSION-VICTORY-032 | static analysis | ● active |
| MISSION-VICTORY-033 | mixed | ● active |
| MISSION-VICTORY-034 | static analysis | ● active (amended) |
| MISSION-VICTORY-035 | static analysis | ● active (partially retracted, amended) |
| MISSION-VICTORY-036 | mixed | ● active (amended) |
| MISSION-DEFEAT-059 | static analysis | ● active (amended) |
| MISSION-LOAD-060 | static analysis | ● active (amended) |
| MISSION-LOAD-061 | static analysis | ● active (amended) |
| MISSION-063 | static analysis | ● active (amended, partially retracted) |
| MISSION-064 | static analysis | ● active |
| MISSION-065 | static analysis | ● active |
| MISSION-066 | static analysis | ● active |
| MISSION-067 | static analysis | ● active |
| MISSION-068 | static analysis | ● active |
| MISSION-069 | static analysis | ● active (amended) |
| MISSION-REPORT-070 | observation | ● active |
| MISSION-MAP-073 | static analysis | ● active |
| MISSION-DROP-074 | static analysis | ● active |
| MISSION-M100-079 | static analysis | ● active (amended) |
| MISSION-083 | static analysis | ● active |
| MISSION-084 | static analysis | ● active |
| MISSION-085 | static analysis | ● active |
| MISSION-086 | static analysis | ● active |
| MISSION-087 | static analysis | ● active (amended) |
| MISSION-088 | mixed | ● active |
| MISSION-ROUTE-092 | mixed | ● active |
| MISSION-ROUTE-093 | mixed | ● active |
| MISSION-ROUTE-094 | mixed | ● active |
| MISSION-098 | static analysis | ● active (amended) |
| MISSION-099 | static analysis | ● active (amended) |
| MISSION-100 | static analysis | ● active (amended, branch candidate) |
| MISSION-103 | static analysis | ● active |
| MISSION-107 | static analysis | ✔ promoted (amended) |
| MISSION-108 | static analysis | ● active (amended) |
| MISSION-112 | static analysis | ● active (amended) |
| MISSION-113 | static analysis | ● active (amended) |
| MISSION-109 | static analysis | ● active |
| MISSION-110 | static analysis | ● active |
| MISSION-115 | static analysis | ● active |
| MISSION-118 | static analysis | ● active (amended) |
| MISSION-119 | mixed | ● active (partially retracted) |
| MISSION-120 | static analysis | ● active |
| MISSION-121 | static analysis | ● active (amended) |
| MISSION-168 | static analysis | ✔ promoted |
| MISSION-169 | static analysis | ✔ promoted (amended) |
| MISSION-170 | static analysis | ✔ promoted |
| MISSION-171 | static analysis | ✔ promoted |
| MISSION-172 | static analysis | ✔ promoted |
| MISSION-173 | static analysis | ✔ promoted |
| MISSION-174 | static analysis | ✔ promoted (amended) |
| MISSION-180 | static analysis | ✔ promoted |
| MISSION-181 | static analysis | ✔ promoted (partially retracted) |
| MISSION-182 | static analysis | ✔ promoted (amended) |
| MISSION-183 | static analysis | ✔ promoted |
| MISSION-184 | static analysis | ✔ promoted (amended) |
| MISSION-185 | static analysis | ✔ promoted |
| MISSION-186 | static analysis | ✔ promoted (amended) |
| MISSION-222 | static analysis | ✔ promoted |
| MISSION-226 | static analysis | ● active |
| MISSION-240 | static analysis | ● active (branch candidate, amended) |
| MISSION-241 | static analysis | ● active (amended, branch candidate) |
| MISSION-244 | static analysis | ● active (branch candidate) |
| MISSION-266 | static analysis | ● active (branch candidate) |
| MISSION-261 | static analysis | ● active (branch candidate) |
| MISSION-281 | static analysis | ● active (branch candidate) |
| MISSION-286 | static analysis | ● active (branch candidate) |
| MISSION-287 | static analysis | ● active (branch candidate) |
| MISSION-296 | static analysis | ● active (branch candidate) |
| MISSION-306 | static analysis | ● active (branch candidate) |
| MISSION-307 | static analysis | ● active (branch candidate, amended) |
| MISSION-316 | static analysis | ● active (branch candidate) |
| MISSION-317 | static analysis | ● active (branch candidate) |
| MISSION-321 | static analysis | ● active (branch candidate) |
| MISSION-336 | static analysis | ● active (branch candidate) |
| MISSION-341 | static analysis | ● active (branch candidate) |
| MISSION-351 | static analysis | ● active (amended, partially retracted, branch candidate) |
| MISSION-356 | static analysis | ● active |
| MISSION-389 | static analysis | ✔ promoted |
| MISSION-401 | static analysis | ✔ promoted (amended) |
| MISSION-407 | mixed | ● active |

## Ledger move

| ID | Method | Status |
|---|---|---|
| MOVE-216 | static analysis | ● active |
| MOVE-217 | static analysis | ● active |
| MOVE-218 | static analysis | ● active |
| MOVE-219 | static analysis | ● active |
| MOVE-220 | static analysis | ● active |
| MOVE-SEARCH-001 | static analysis | ● active |
| MOVE-COST-002 | static analysis | ● active |
| MOVE-TERM-003 | static analysis | ● active (amended, partially retracted) |
| MOVE-ROUTE-004 | static analysis | ● active |
| MOVE-PLANE-005 | static analysis | ● active |
| MOVE-PARAM-006 | static analysis | ● active |
| MOVE-CLAIM-007 | static analysis | ● active |
| MOVE-WAIT-008 | static analysis | ● active |
| MOVE-TICK-009 | static analysis | ● active (amended, partially retracted) |
| MOVE-STEP-010 | static analysis | ● active (amended, partially retracted) |
| MOVE-SPEED-011 | static analysis | ● active |
| MOVE-REFRESH-012 | static analysis | ● active (amended) |
| MOVE-TICK-013 | static analysis | ● active |
| MOVE-TICK-014 | static analysis | ● active (amended, contested, partially retracted) |
| MOVE-TICK-015 | static analysis | ● active |
| MOVE-ID-016 | static analysis | ● active |
| MOVE-TICK-017 | static analysis | ● active |
| MOVE-ALT-018 | static analysis | ● active |
| MOVE-ALT-019 | static analysis | ● active |
| MOVE-ALT-020 | static analysis | ● active (amended) |
| MOVE-ALT-021 | static analysis | ● active |
| MOVE-ALT-022 | static analysis | ● active |
| MOVE-ORDER-023 | static analysis | ● active (partially retracted) |
| MOVE-DOM-024 | static analysis | ● active |
| MOVE-DOM-025 | static analysis | ● active |
| MOVE-DOM-026 | mixed | ● active |
| MOVE-DOM-027 | static analysis | ● active |
| MOVE-DOM-028 | static analysis | ● active |
| MOVE-RATE-029 | static analysis | ● active |
| MOVE-GROUP-030 | static analysis | ● active (amended, partially retracted) |
| MOVE-TURN-031 | static analysis | ● active (partially retracted) |
| MOVE-CLOCK-032 | static analysis | ● active |
| MOVE-LIMIT-033 | static analysis | ● active |
| MOVE-DIR-034 | static analysis | ● active |
| MOVE-GATE-035 | static analysis | ● active |
| MOVE-FORM-036 | static analysis | ● active (amended) |
| MOVE-GROUP-037 | static analysis | ● active |
| MOVE-AREA-038 | static analysis | ● active |
| MOVE-GATE-039 | static analysis | ● active (amended) |
| MOVE-STEP-040 | static analysis | ● active |
| MOVE-EFFLIST-041 | static analysis | ● active |
| MOVE-072 | static analysis | ● active (amended) |
| MOVE-073 | static analysis | ● active (amended) |
| MOVE-208 | static analysis | ● active |
| MOVE-TURN-044 | static analysis | ✔ promoted |
| MOVE-RATE-052 | static analysis | ✔ promoted |
| MOVE-RATE-053 | static analysis | ✔ promoted |
| MOVE-RATE-054 | static analysis | ✔ promoted |
| MOVE-RATE-055 | static analysis | ✔ promoted |
| MOVE-EVENT-060 | static analysis | ✔ promoted |
| MOVE-EVENT-061 | static analysis | ✔ promoted |
| MOVE-080 | static analysis | ● active |
| MOVE-081 | static analysis | ● active |
| MOVE-082 | static analysis | ● active |
| MOVE-083 | static analysis | ● active |
| MOVE-084 | static analysis | ● active (partially retracted) |
| MOVE-085 | static analysis | ● active (amended) |
| MOVE-086 | static analysis | ● active (amended, partially retracted) |
| MOVE-087 | static analysis | ● active (amended) |
| MOVE-088 | static analysis | ● active (amended) |
| MOVE-089 | static analysis | ● active |
| MOVE-090 | static analysis | ● active |
| MOVE-093 | static analysis | ● active (amended) |
| MOVE-094 | static analysis | ● active |
| MOVE-095 | static analysis | ● active (amended) |
| MOVE-096 | static analysis | ● active (amended) |
| MOVE-097 | static analysis | ● active |
| MOVE-098 | static analysis | ● active (amended) |
| MOVE-099 | static analysis | ● active |
| MOVE-100 | static analysis | ● active |
| MOVE-105 | static analysis | ✔ promoted |
| MOVE-106 | static analysis | ✔ promoted (amended) |
| MOVE-107 | static analysis | ✔ promoted (amended) |
| MOVE-113 | static analysis | ● active (amended) |
| MOVE-114 | static analysis | ● active (amended) |
| MOVE-115 | static analysis | ✔ promoted |
| MOVE-116 | static analysis | ✔ promoted |
| MOVE-119 | static analysis | ✔ promoted |
| MOVE-120 | static analysis | ✔ promoted (amended) |
| MOVE-121 | static analysis | ✔ promoted (amended) |
| MOVE-122 | static analysis | ✔ promoted (amended) |
| MOVE-125 | static analysis | ✔ promoted (amended) |
| MOVE-126 | static analysis | ✔ promoted |
| MOVE-127 | static analysis | ✔ promoted |
| MOVE-128 | static analysis | ✔ promoted |
| MOVE-129 | static analysis | ✔ promoted (amended) |
| MOVE-130 | static analysis | ✔ promoted |
| MOVE-131 | static analysis | ✔ promoted |
| MOVE-132 | static analysis | ✔ promoted (amended) |
| MOVE-133 | static analysis | ✔ promoted |
| MOVE-134 | static analysis | ✔ promoted (amended, partially retracted) |
| MOVE-135 | static analysis | ● active (branch candidate) |
| MOVE-136 | static analysis | ● active (branch candidate) |
| MOVE-137 | static analysis | ● active (amended, branch candidate) |
| MOVE-141 | static analysis | ✔ promoted |
| MOVE-142 | static analysis | ✔ promoted |
| MOVE-144 | static analysis | ✔ promoted (branch candidate) |
| MOVE-148 | static analysis | ✔ promoted (branch candidate, amended) |
| MOVE-149 | static analysis | ✔ promoted (branch candidate) |
| MOVE-156 | static analysis | ● active (amended) |
| MOVE-157 | static analysis | ● active |
| MOVE-158 | static analysis | ● active (amended) |
| MOVE-171 | static analysis | ● active (amended) |
| MOVE-174 | static analysis | ● active |
| MOVE-175 | static analysis | ● active |
| MOVE-176 | static analysis | ● active |
| MOVE-177 | static analysis | ● active |
| MOVE-181 | static analysis | ● active |
| MOVE-182 | static analysis | ● active |
| MOVE-183 | static analysis | ● active |
| MOVE-184 | static analysis | ● active |
| MOVE-187 | static analysis | ● active |
| MOVE-278 | static analysis | ● active (branch candidate) |
| MOVE-191 | mixed | ● active (branch candidate) |
| MOVE-192 | static analysis | ✔ promoted (branch candidate, amended) |
| MOVE-194 | static analysis | ✔ promoted (branch candidate) |
| MOVE-195 | static analysis | ✔ promoted (branch candidate) |
| MOVE-196 | static analysis | ✔ promoted (branch candidate) |
| MOVE-197 | static analysis | ✔ promoted (branch candidate) |
| MOVE-205 | static analysis | ● active |
| MOVE-199 | static analysis | ✔ promoted (amended, branch candidate) |
| MOVE-200 | static analysis | ✔ promoted (branch candidate, amended) |
| MOVE-201 | static analysis | ✔ promoted (branch candidate) |
| MOVE-240 | static analysis | ✔ promoted (amended) |
| MOVE-241 | static analysis | ✔ promoted |
| MOVE-242 | static analysis | ✔ promoted (amended) |
| MOVE-243 | mixed | ✔ promoted |
| MOVE-230 | static analysis | ● active (amended) |
| MOVE-282 | static analysis | ● active |
| MOVE-283 | static analysis | ● active |
| MOVE-250 | static analysis | ● active |
| MOVE-292 | static analysis | ● active |
| MOVE-304 | static analysis | ● active |
| MOVE-305 | static analysis | ● active (amended) |
| MOVE-309 | static analysis | ● active (amended) |
| MOVE-318 | static analysis | ● active |
| MOVE-319 | static analysis | ● active |
| MOVE-321 | static analysis | ● active |
| MOVE-338 | static analysis | ● active (amended) |
| MOVE-332 | static analysis | ● active |
| MOVE-394 | static analysis | ● active |
| MOVE-395 | static analysis | ● active (amended) |
| MOVE-424 | static analysis | ● active |
| MOVE-425 | static analysis | ● active |
| MOVE-426 | static analysis | ● active |
| MOVE-354 | static analysis | ● active (amended) |
| MOVE-355 | static analysis | ● active (amended) |
| MOVE-404 | static analysis | ● active (amended) |
| MOVE-405 | static analysis | ● active (amended) |
| MOVE-406 | static analysis | ● active (amended) |
| MOVE-440 | static analysis | ● active (branch candidate) |
| MOVE-434 | static analysis | ✔ promoted |
| MOVE-435 | static analysis | ✔ promoted (amended) |
| MOVE-436 | mixed | ✔ promoted |
| MOVE-437 | mixed | ✔ promoted |
| MOVE-438 | static analysis | ✔ promoted (amended) |
| MOVE-470 | static analysis | ● active |
| MOVE-471 | static analysis | ● active |
| MOVE-472 | static analysis | ● active |
| MOVE-473 | static analysis | ● active |
| MOVE-501 | static analysis | ● active (branch candidate) |
| MOVE-511 | static analysis | ● active (branch candidate) |
| MOVE-521 | static analysis | ● active (branch candidate) |
| MOVE-522 | static analysis | ● active (amended, branch candidate) |
| MOVE-541 | static analysis | ● active (amended, branch candidate) |
| MOVE-561 | static analysis | ● active (branch candidate) |
| MOVE-562 | static analysis | ● active (branch candidate) |
| MOVE-618 | static analysis | ✔ promoted (amended) |
| MOVE-641 | static analysis | ✔ promoted |
| MOVE-645 | mixed | ● active |

## Ledger pal

| ID | Method | Status |
|---|---|---|
| PAL-FILE-001 | static analysis | ● active |
| PAL-KEY-002 | static analysis | ● active |
| PAL-NAME-003 | static analysis | ● active |
| PAL-TIER-004 | static analysis | ● active |
| PAL-FACE-005 | static analysis | ● active |
| PAL-XFORM-006 | mixed | ● active |
| PAL-OWN-007 | static analysis | ● active (amended) |
| PAL-CORP-008 | mixed | ● active |
| PAL-LIMIT-009 | static analysis | ● active |
| PAL-MODE4-010 | static analysis |  |
| PAL-PROJ-011 | static analysis | ● active |
| PAL-SHADE-012 | static analysis | ● active (amended) |
| PAL-SHADE-013 | static analysis | ● active (amended) |
| PAL-FIGURE-014 | static analysis | ● active (amended) |
| PAL-SLOT-015 | mixed | ● active |
| PAL-BAND-016 | static analysis | ● active |
| PAL-LIMIT-017 | static analysis | ● active |
| PAL-RULE-021 | static analysis | ● active |
| PAL-FIRST-022 | static analysis | ● active |
| PAL-JOIN-023 | static analysis | ● active |
| PAL-BLIT-024 | static analysis | ● active |

## Ledger party

| ID | Method | Status |
|---|---|---|
| PARTY-OWN-001 | static analysis | ● active |
| PARTY-ROSTER-002 | static analysis | ● active (amended, superseded) |
| PARTY-FLAG-003 | static analysis | ● active (amended, partially retracted) |
| PARTY-CULL-004 | static analysis | ● active |
| PARTY-CARRY-005 | static analysis | ● active (amended) |
| PARTY-LOSS-006 | static analysis | ● active |
| PARTY-MERC-007 | mixed | ● active (amended, partially retracted) |
| PARTY-SESSION-008 | static analysis | ● active (partially retracted) |
| PARTY-GROUP-009 | static analysis | ● active (amended) |
| PARTY-ORIGIN-010 | static analysis | ● active (partially retracted) |
| PARTY-WRITE-011 | static analysis | ● active (amended) |
| PARTY-INSTALL-012 | static analysis | ● active (amended) |
| PARTY-GATE-013 | static analysis | ● active |
| PARTY-PERSIST-014 | static analysis | ● active (amended) |
| PARTY-MONEY-015 | static analysis | ● active (partially retracted) |
| PARTY-MONEY-016 | static analysis | ✔ promoted |
| PARTY-ADDHERO-017 | static analysis | ● active |
| PARTY-MONEY-018 | mixed | ● active (partially retracted) |
| PARTY-MONEY-024 | static analysis | ✔ promoted |
| PARTY-JOIN-025 | static analysis | ● active (amended) |
| PARTY-ENDCULL-026 | static analysis | ● active (partially retracted, amended) |
| PARTY-BAND-027 | static analysis | ✖ retracted |
| PARTY-PERSIST-028 | static analysis | ● active (amended, superseded) |
| PARTY-JOINCORPUS-029 | mixed | ● active (amended, partially retracted) |
| PARTY-M20-030 | mixed | ● active |
| PARTY-M20-031 | static analysis | ● active |
| PARTY-M20-032 | mixed | ● active (amended) |
| PARTY-M100-033 | static analysis | ● active |
| PARTY-M100-034 | static analysis | ● active (amended) |
| PARTY-037 | static analysis | ● active (amended) |
| PARTY-038 | static analysis | ● active |
| PARTY-039 | static analysis | ● active |
| PARTY-040 | static analysis | ● active |
| PARTY-041 | static analysis | ● active |
| PARTY-042 | static analysis | ● active |
| PARTY-043 | static analysis | ● active (amended) |
| PARTY-047 | mixed | ✔ promoted |
| PARTY-055 | static analysis | ✔ promoted |
| PARTY-060 | static analysis | ✔ promoted |
| PARTY-072 | static analysis | ✔ promoted (amended) |
| PARTY-056 | static analysis | ✔ promoted |
| PARTY-102 | static analysis | ● active (branch candidate) |
| PARTY-103 | static analysis | ● active (amended, branch candidate) |
| PARTY-100 | static analysis | ● active (amended) |
| PARTY-104 | static analysis | ● active (branch candidate) |
| PARTY-106 | static analysis | ✔ promoted |

## Ledger reg

| ID | Method | Status |
|---|---|---|
| REG-099 | static analysis | ✔ promoted (amended) |
| REG-100 | static analysis | ✔ promoted |
| REG-101 | static analysis | ✔ promoted |
| REG-102 | static analysis | ✔ promoted |
| REG-LOC-016 | mixed | ● active (amended) |
| REG-FMT-017 | mixed | ● active (amended) |
| REG-UNITS-018 | static analysis | ● active (amended) |
| REG-ROSTER-019 | mixed | ● active (partially retracted) |
| REG-OBJ-020 | mixed | ● active (amended) |
| REG-OBJ-039 | mixed | ● active |
| REG-STR-021 | static analysis | ● active (amended) |
| REG-STR-040 | mixed | ● active (partially retracted) |
| REG-PROJ-022 | mixed | ● active (amended) |
| REG-PROJ-041 | mixed | ● active |
| EDITOR-023 | mixed | ● active |
| REG-VAL-024 | mixed | ● active (amended) |
| REG-VAL-025 | mixed | ● active (amended) |
| REG-VAL-026 | mixed | ● active (amended) |
| REG-VAL-027 | mixed | ● active (amended) |
| REG-VAL-028 | mixed | ● active (amended) |
| REG-VAL-029 | mixed | ● active (amended) |
| REG-VAL-030 | mixed | ● active (partially retracted) |
| REG-FMT-031 | static analysis | ● active |
| REG-REC-032 | static analysis | ● active (amended, partially retracted) |
| REG-KIND-033 | static analysis | ● active |
| REG-KIND-034 | static analysis | ● active (partially retracted) |
| REG-DBL-035 | static analysis | ● active |
| REG-TEXT-036 | static analysis | ● active (amended) |
| REG-TEXT-037 | mixed | ● active |
| REG-LOC-038 | static analysis | ● active |
| REG-MAT-042 | mixed | ● active |
| REG-VAL-043 | mixed | ● active |
| REG-KEY-044 | static analysis | ● active (amended) |
| REG-KEY-045 | static analysis | ● active |
| REG-OBJ-046 | static analysis | ● active (amended) |
| REG-OBJ-047 | static analysis | ● active |
| REG-UNITS-049 | static analysis | ● active (amended) |
| REG-UNITS-050 | static analysis | ● active (amended) |
| REG-UNITS-051 | static analysis | ● active |
| REG-ROSTER-052 | static analysis | ● active |
| REG-CUT-053 | static analysis | ● active |
| REG-KEY-054 | static analysis | ● active (partially retracted) |
| REG-NAME-055 | static analysis | ● active |
| REG-KIND-056 | static analysis | ● active |
| REG-SFX-057 | mixed | ● active |
| REG-NPC-058 | static analysis | ● active (amended) |
| REG-SCN-059 | static analysis | ● active (amended) |
| REG-AI-060 | mixed | ● active |
| REG-UNITS-061 | static analysis | ✔ promoted (partially retracted) |
| REG-SCN-062 | static analysis | ● active (amended, partially retracted) |
| REG-SCN-063 | static analysis | ● active (amended, partially retracted) |
| REG-SCN-064 | static analysis | ● active (amended, partially retracted) |
| REG-SCN-065 | static analysis | ● active |
| REG-GMAP-066 | static analysis | ● active (amended, partially retracted) |
| REG-SCN-067 | static analysis | ● active (amended) |
| REG-STR-080 | static analysis | ● active |
| REG-STR-081 | static analysis | ● active |
| REG-STR-082 | static analysis | ● active |
| REG-PICT-083 | static analysis | ● active |
| REG-PROJ-086 | static analysis | ● active (amended, superseded) |
| REG-PROJ-087 | static analysis | ● active |
| REG-NPC-088 | static analysis | ● active |
| REG-NPC-089 | static analysis | ● active (amended, partially retracted) |
| REG-NPC-090 | static analysis | ● active |
| REG-NPC-091 | static analysis | ● active (amended, partially retracted) |
| REG-DESC-096 | mixed | ● active |
| REG-SCN-097 | static analysis | ● active (amended) |
| REG-SCN-098 | static analysis | ● active |
| REG-104 | static analysis | ✔ promoted |
| REG-105 | static analysis | ✔ promoted |
| REG-106 | static analysis | ✔ promoted |
| REG-107 | mixed | ✔ promoted |
| REG-108 | static analysis | ✔ promoted |
| REG-109 | static analysis | ✔ promoted |
| REG-110 | static analysis | ✔ promoted |
| REG-111 | static analysis | ✔ promoted |
| REG-INNCLOSE-116 | mixed | ● active |
| REG-118 | static analysis | ● active (partially retracted) |
| REG-INNSTAGE-117 | static analysis | ● active |
| REG-EDLOAD-121 | static analysis | ● active |
| REG-INMAP-122 | static analysis | ● active |
| REG-125 | mixed | ✔ promoted (branch candidate) |
| REG-126 | static analysis | ✔ promoted (branch candidate) |

## Ledger res

| ID | Method | Status |
|---|---|---|
| RES-MAGIC-001 | mixed | ✔ promoted |
| RES-HDR-002 | static analysis | ✔ promoted |
| RES-HDR-003 | mixed | ✔ promoted (amended) |
| RES-HDR-004 | mixed | ✔ promoted (amended) |
| RES-HDR-005 | static analysis | ✔ promoted |
| RES-HDR-006 | mixed | ● active |
| RES-NODE-007 | static analysis | ✔ promoted |
| RES-NODE-008 | mixed | ✔ promoted |
| RES-TREE-009 | mixed | ✔ promoted (amended) |
| RES-SCOPE-010 | mixed | ✔ promoted |
| RES-NODE-011 | static analysis | ● active (amended) |
| RES-HDR-012 | mixed | ● active (amended, superseded) |
| RES-HDR-013 | mixed | ● active (amended, partially retracted) |
| RES-NODE-014 | mixed | ● active (amended) |
| RES-SCOPE-015 | static analysis | ● active |
| RES-NODE-016 | static analysis | ● active |
| RES-HDR-017 | static analysis | ● active |
| RES-HDR-018 | static analysis | ● active (partially retracted) |
| RES-NODE-019 | static analysis | ● active (partially retracted) |
| RES-CODE-020 | static analysis | ● active (partially retracted) |
| RES-TEXT-021 | static analysis | ● active |
| RES-TEXT-022 | mixed | ● active |
| RES-LOOKUP-023 | static analysis | ● active (partially retracted) |
| RES-IDENT-024 | static analysis | ● active (amended) |
| RES-OPEN-026 | static analysis | ● active |
| RES-PATH-025 | static analysis | ● active (partially retracted) |
| RES-OPEN-027 | static analysis | ● active |
| RES-GEOM-028 | mixed | ● active |
| RES-HDR-029 | mixed | ● active |
| RES-HDR-030 | mixed | ● active |
| RES-SET-032 | static analysis | ● active (partially retracted) |
| RES-ORDER-033 | static analysis | ● active |
| RES-IDENT-034 | static analysis | ● active |
| RES-MASK-035 | static analysis | ● active |
| RES-CASE-036 | static analysis | ● active |
| RES-DIR-037 | static analysis | ● active (partially retracted) |
| RES-COLL-038 | mixed | ● active (partially retracted) |
| RES-ACCEPT-031 | mixed | ● active (amended) |
| RES-HDR-001 | mixed | ● active (amended) |
| RES-039 | static analysis | ✔ promoted |
| RES-040 | static analysis | ✔ promoted |
| RES-041 | static analysis | ✔ promoted |

## Ledger rom2-asset

| ID | Method | Status |
|---|---|---|
| R2-ASSET-001 | observation | ✔ promoted |
| R2-ASSET-002 | observation | ✔ promoted (amended) |
| R2-ASSET-003 | observation | ✔ promoted |
| R2-ASSET-004 | observation | ✔ promoted |
| R2-ASSET-005 | observation | ✔ promoted |
| R2-ASSET-006 | observation | ✔ promoted |
| R2-ASSET-007 | observation | ✔ promoted |
| R2-ASSET-008 | observation | ✔ promoted |
| R2-ASSET-009 | observation | ✔ promoted |
| R2-ASSET-010 | observation | ✔ promoted |
| R2-ASSET-011 | observation | ✔ promoted |
| R2-ASSET-012 | observation | ✔ promoted |
| R2-ASSET-017 | mixed | ✔ promoted |
| R2-ASSET-018 | mixed | ✔ promoted |
| R2-ASSET-019 | static analysis | ✔ promoted (amended) |
| R2-ASSET-020 | static analysis | ✔ promoted |
| R2-ASSET-021 | static analysis | ✔ promoted |
| R2-ASSET-022 | static analysis | ✔ promoted |
| R2-ASSET-023 | static analysis | ✔ promoted |
| R2-ASSET-024 | static analysis | ✔ promoted (amended) |
| R2-ASSET-025 | mixed | ✔ promoted |
| R2-ASSET-026 | static analysis | ✔ promoted |
| R2-ASSET-027 | static analysis | ✔ promoted (partially retracted) |
| R2-ASSET-029 | static analysis | ✔ promoted |
| R2-ASSET-030 | mixed | ✔ promoted |
| R2-ASSET-031 | mixed | ✔ promoted |
| R2-ASSET-032 | mixed | ✔ promoted |
| R2-ASSET-033 | static analysis | ✔ promoted |
| R2-ASSET-674 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-680 | mixed | ● active (branch candidate, amended) |
| R2-ASSET-681 | mixed | ● active (branch candidate) |
| R2-ASSET-682 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-638 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-626 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-627 | static analysis | ● active (branch candidate) |
| R2-ASSET-620 | static analysis | ● active (branch candidate) |
| R2-ASSET-578 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-584 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-590 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-591 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-554 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-555 | static analysis | ● active (branch candidate) |
| R2-ASSET-556 | static analysis | ● active (branch candidate) |
| R2-ASSET-313 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-314 | mixed | ✔ promoted (branch candidate, amended) |
| R2-ASSET-315 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-316 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-317 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-318 | mixed | ✔ promoted (branch candidate, amended) |
| R2-ASSET-319 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-320 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-049 | mixed | ● active (branch candidate) |
| R2-ASSET-050 | mixed | ● active (branch candidate) |
| R2-ASSET-051 | mixed | ● active (branch candidate) |
| R2-ASSET-052 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-057 | mixed | ● active (branch candidate) |
| R2-ASSET-058 | mixed | ● active (branch candidate) |
| R2-ASSET-059 | static analysis | ● active (branch candidate) |
| R2-ASSET-060 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-063 | mixed | ● active (branch candidate) |
| R2-ASSET-064 | mixed | ● active (branch candidate) |
| R2-ASSET-065 | mixed | ● active (branch candidate) |
| R2-ASSET-066 | static analysis | ● active (branch candidate) |
| R2-ASSET-069 | mixed | ● active (branch candidate) |
| R2-ASSET-070 | mixed | ● active (branch candidate) |
| R2-ASSET-073 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-075 | mixed | ● active (branch candidate) |
| R2-ASSET-076 | static analysis | ● active (branch candidate) |
| R2-ASSET-080 | mixed | ● active (branch candidate) |
| R2-ASSET-081 | static analysis | ● active (branch candidate, amended) |
| R2-ASSET-083 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-084 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-085 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-088 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-089 | static analysis | ● active (branch candidate) |
| R2-ASSET-090 | mixed | ● active (branch candidate) |
| R2-ASSET-093 | mixed | ● active (amended) |
| R2-ASSET-109 | static analysis | ● active |
| R2-ASSET-097 | static analysis | ● active |
| R2-ASSET-098 | mixed | ● active |
| R2-ASSET-101 | static analysis | ● active |
| R2-ASSET-102 | mixed | ● active |
| R2-ASSET-103 | static analysis | ● active (amended) |
| R2-ASSET-107 | mixed | ● active |
| R2-ASSET-111 | static analysis | ● active |
| R2-ASSET-115 | mixed | ● active |
| R2-ASSET-119 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-120 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-121 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-122 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-123 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-124 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-125 | mixed | ● active |
| R2-ASSET-129 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-130 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-131 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-132 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-135 | mixed | ● active |
| R2-ASSET-136 | mixed | ● active |
| R2-ASSET-141 | mixed | ● active |
| R2-ASSET-142 | mixed | ● active |
| R2-ASSET-145 | mixed | ● active |
| R2-ASSET-146 | mixed | ● active |
| R2-ASSET-148 | observation | ● active (amended) |
| R2-ASSET-150 | observation | ● active |
| R2-ASSET-152 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-154 | mixed | ● active |
| R2-ASSET-160 | mixed | ● active (partially retracted, branch candidate) |
| R2-ASSET-162 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-164 | mixed | ● active (branch candidate) |
| R2-ASSET-172 | mixed | ● active (branch candidate) |
| R2-ASSET-173 | mixed | ● active (branch candidate) |
| R2-ASSET-176 | mixed | ● active (branch candidate) |
| R2-ASSET-177 | mixed | ● active (branch candidate) |
| R2-ASSET-178 | mixed | ● active (branch candidate) |
| R2-ASSET-179 | mixed | ● active (branch candidate) |
| R2-ASSET-180 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-182 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-185 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-187 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-188 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-189 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-190 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-192 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-198 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-202 | mixed | ● active (branch candidate) |
| R2-ASSET-207 | static analysis | ● active (branch candidate) |
| R2-ASSET-208 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-209 | mixed | ● active (branch candidate) |
| R2-ASSET-210 | mixed | ● active |
| R2-ASSET-215 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-218 | mixed | ● active (branch candidate) |
| R2-ASSET-219 | mixed | ● active (branch candidate) |
| R2-ASSET-212 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-224 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-222 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-226 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-228 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-229 | mixed | ● active (branch candidate) |
| R2-ASSET-230 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-231 | static analysis | ● active (branch candidate) |
| R2-ASSET-232 | static analysis | ● active (branch candidate, amended) |
| R2-ASSET-233 | static analysis | ● active (branch candidate, amended) |
| R2-ASSET-234 | mixed | ● active (branch candidate) |
| R2-ASSET-237 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-238 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-239 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-240 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-243 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-244 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-269 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-270 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-271 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-272 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-273 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-247 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-248 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-249 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-261 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-262 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-263 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ASSET-253 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-254 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ASSET-255 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-256 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-257 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ASSET-258 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-259 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-297 | static analysis | ● active (amended) |
| R2-ASSET-298 | mixed | ● active (amended) |
| R2-ASSET-333 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-334 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-293 | mixed | ● active (amended) |
| R2-ASSET-327 | mixed | ● active (branch candidate) |
| R2-ASSET-328 | static analysis | ● active (branch candidate) |
| R2-ASSET-343 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-359 | static analysis | ● active |
| R2-ASSET-360 | mixed | ● active |
| R2-ASSET-361 | mixed | ● active |
| R2-ASSET-371 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-363 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-364 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-375 | mixed | ● active (branch candidate) |
| R2-ASSET-383 | mixed | ● active (amended) |
| R2-ASSET-386 | static analysis | ● active (branch candidate) |
| R2-ASSET-387 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-379 | mixed | ● active (branch candidate, amended) |
| R2-ASSET-403 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-397 | static analysis | ✔ promoted (branch candidate) |
| R2-ASSET-419 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-420 | static analysis | ● active (amended, branch candidate) |
| R2-ASSET-421 | mixed | ● active (amended, branch candidate) |
| R2-ASSET-422 | static analysis | ● active (branch candidate, amended) |
| R2-ASSET-423 | mixed | ● active (branch candidate, amended) |
| R2-ASSET-469 | static analysis | ● active (amended) |
| R2-ASSET-470 | static analysis | ● active (amended) |
| R2-ASSET-490 | static analysis | ● active (branch candidate) |
| R2-ASSET-471 | mixed | ● active |
| R2-ASSET-472 | mixed | ● active |
| R2-ASSET-415 | mixed | ✔ promoted (branch candidate) |
| R2-ASSET-494 | static analysis | ● active |
| R2-ASSET-495 | static analysis | ● active (amended) |
| R2-ASSET-777 | static analysis | ● active (branch candidate) |

## Ledger rom2-engine

| ID | Method | Status |
|---|---|---|
| R2-ENGINE-7951 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7952 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7953 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7674 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7675 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7676 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7677 | mixed | ● active (branch candidate) |
| R2-ENGINE-7664 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7630 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7631 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7615 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7616 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7617 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7618 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7619 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7515 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7516 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7517 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7518 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7519 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7540 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7541 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7542 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7543 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7544 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7565 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7566 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7567 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7568 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-7569 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7570 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7490 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7491 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7492 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7493 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7494 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7460 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7420 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7421 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7422 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7423 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7424 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7425 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7426 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7100 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7101 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7102 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7103 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7104 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7105 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7106 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6970 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6971 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6972 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6973 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6974 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6975 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6976 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6977 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6978 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6979 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6980 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6981 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6982 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6983 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6984 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7000 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7001 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7002 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7003 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7004 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7005 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7006 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7007 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7008 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7009 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7010 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7011 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7012 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7030 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7031 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7032 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7033 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7034 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7035 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7036 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7037 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7038 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7039 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6850 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6851 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6852 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6853 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6854 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6855 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6856 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6857 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6858 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6859 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6860 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6861 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6862 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6820 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6821 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6822 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6823 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6824 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6825 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6826 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6827 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6828 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6829 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6830 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6831 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6832 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6790 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6791 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6792 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6793 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6794 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6795 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6796 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6797 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6798 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6799 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6800 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6801 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6802 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6880 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6881 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6882 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6883 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6884 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6885 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6886 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6940 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6941 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6942 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6943 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6944 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6945 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6946 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6947 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6948 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6910 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6911 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6912 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6913 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6914 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6915 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6916 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6917 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6918 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6919 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6920 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6921 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6922 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6700 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6701 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6702 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6703 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6704 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6705 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6670 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6671 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6672 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6673 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6674 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6675 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6676 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6677 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6678 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6679 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6680 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6681 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6682 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6683 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6760 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6761 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6762 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6763 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6764 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6765 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6766 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6730 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6731 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6732 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6733 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6734 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6735 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6490 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6491 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6492 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6493 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6494 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6495 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6496 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6497 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6498 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6499 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6500 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6501 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6520 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6521 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6522 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6523 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6524 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6525 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6526 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6527 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6528 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6529 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6460 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6461 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6462 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6463 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6464 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6465 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6466 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6467 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6468 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6469 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-6470 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6471 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6472 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6610 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6611 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6612 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6613 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6614 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6615 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6616 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6617 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6618 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6619 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6620 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6621 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6622 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6623 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6550 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6551 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6552 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6553 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6554 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6555 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6556 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6557 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6558 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6559 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6560 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6640 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6641 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6642 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6643 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6644 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6645 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6580 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6581 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6582 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6583 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6584 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6585 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6586 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6587 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6588 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6589 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6438 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6439 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6440 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6441 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6442 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6443 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6444 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6445 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6446 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6447 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6318 | static analysis | ● active |
| R2-ENGINE-6319 | static analysis | ● active (amended) |
| R2-ENGINE-6320 | static analysis | ● active |
| R2-ENGINE-6321 | static analysis | ● active |
| R2-ENGINE-6322 | static analysis | ● active (amended) |
| R2-ENGINE-6323 | static analysis | ● active (amended) |
| R2-ENGINE-6324 | static analysis | ● active |
| R2-ENGINE-6288 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6289 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6290 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6291 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6292 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6293 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6294 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6295 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6296 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-6297 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6298 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6348 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6349 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6350 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6351 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6352 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6353 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6354 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6355 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6356 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6357 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6358 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6378 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6379 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6380 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6381 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6382 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6383 | mixed | ● active (branch candidate) |
| R2-ENGINE-6384 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6200 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6408 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6409 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6410 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6411 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6412 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6413 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6414 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6415 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6416 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6417 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6418 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6419 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6258 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6259 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6260 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6261 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6262 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6263 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6264 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6265 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6266 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6267 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6250 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6251 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6252 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6253 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6254 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6230 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6231 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6232 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6233 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6234 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6235 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6170 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6171 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6172 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6173 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6174 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6175 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6176 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6177 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6178 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6179 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6180 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6181 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6182 | mixed | ● active (branch candidate) |
| R2-ENGINE-6183 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6184 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5990 | static analysis | ● active |
| R2-ENGINE-5991 | static analysis | ● active |
| R2-ENGINE-5992 | static analysis | ● active (amended) |
| R2-ENGINE-5993 | static analysis | ● active (amended) |
| R2-ENGINE-5994 | static analysis | ● active (amended) |
| R2-ENGINE-5995 | static analysis | ● active (amended) |
| R2-ENGINE-5996 | static analysis | ● active (amended) |
| R2-ENGINE-5997 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-5998 | static analysis | ● active (amended) |
| R2-ENGINE-5999 | static analysis | ● active |
| R2-ENGINE-6000 | static analysis | ● active (amended) |
| R2-ENGINE-6001 | static analysis | ● active |
| R2-ENGINE-6002 | static analysis | ● active (amended) |
| R2-ENGINE-6050 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6051 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6052 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6053 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6054 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6055 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6056 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6057 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6058 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6059 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6060 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6061 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6062 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6063 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6064 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6065 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6066 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6067 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6110 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6111 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6112 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-6113 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6114 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6115 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6116 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6117 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6118 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6119 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6120 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6121 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6122 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6123 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6124 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6125 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6126 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6127 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6140 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6141 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6142 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6143 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6144 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-6145 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6146 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6147 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6148 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6149 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6150 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6151 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6152 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6153 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6020 | static analysis | ● active (amended) |
| R2-ENGINE-6021 | static analysis | ● active (amended) |
| R2-ENGINE-6022 | static analysis | ● active |
| R2-ENGINE-6023 | static analysis | ● active |
| R2-ENGINE-6024 | static analysis | ● active (amended) |
| R2-ENGINE-6025 | static analysis | ● active |
| R2-ENGINE-6026 | static analysis | ● active |
| R2-ENGINE-6027 | static analysis | ● active (amended) |
| R2-ENGINE-6028 | static analysis | ● active |
| R2-ENGINE-6029 | static analysis | ● active |
| R2-ENGINE-6030 | static analysis | ● active (amended) |
| R2-ENGINE-6031 | static analysis | ● active |
| R2-ENGINE-6032 | static analysis | ● active |
| R2-ENGINE-6033 | static analysis | ● active |
| R2-ENGINE-6034 | static analysis | ● active |
| R2-ENGINE-6035 | static analysis | ● active (amended) |
| R2-ENGINE-6036 | static analysis | ● active |
| R2-ENGINE-5900 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5901 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5902 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5903 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5904 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5905 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5906 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5907 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5908 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5909 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5910 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5880 | static analysis | ● active |
| R2-ENGINE-5881 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5882 | static analysis | ● active (amended) |
| R2-ENGINE-5883 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5884 | static analysis | ● active |
| R2-ENGINE-5885 | static analysis | ● active |
| R2-ENGINE-5886 | static analysis | ● active |
| R2-ENGINE-5887 | static analysis | ● active |
| R2-ENGINE-5850 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5851 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5852 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5853 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5854 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5855 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5856 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5857 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5858 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5859 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5860 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5861 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5862 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5863 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5864 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5280 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5281 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5282 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5283 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5284 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5285 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5286 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5287 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5288 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5289 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-5290 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5291 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5292 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5293 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4790 | static analysis | ● active (amended) |
| R2-ENGINE-2390 | static analysis | ● active |
| R2-ENGINE-2391 | static analysis | ● active |
| R2-ENGINE-2392 | static analysis | ● active (amended) |
| R2-ENGINE-2393 | static analysis | ● active (amended) |
| R2-ENGINE-2394 | static analysis | ● active (amended) |
| R2-ENGINE-2395 | static analysis | ● active (amended) |
| R2-ENGINE-2396 | static analysis | ● active (amended) |
| R2-ENGINE-2310 | static analysis | ● active (amended) |
| R2-ENGINE-2311 | static analysis | ● active |
| R2-ENGINE-2312 | static analysis | ● active |
| R2-ENGINE-2313 | static analysis | ● active (amended) |
| R2-ENGINE-2314 | static analysis | ● active |
| R2-ENGINE-2315 | static analysis | ● active |
| R2-ENGINE-2316 | static analysis | ● active (amended) |
| R2-ENGINE-2317 | static analysis | ● active (amended) |
| R2-ENGINE-2318 | static analysis | ● active (amended) |
| R2-ENGINE-2365 | static analysis | ● active (amended) |
| R2-ENGINE-2366 | static analysis | ● active (amended) |
| R2-ENGINE-2367 | static analysis | ● active (amended) |
| R2-ENGINE-2368 | static analysis | ● active (amended) |
| R2-ENGINE-2369 | static analysis | ● active (amended) |
| R2-ENGINE-2370 | mixed | ● active (amended) |
| R2-ENGINE-2371 | mixed | ● active |
| R2-ENGINE-2372 | static analysis | ● active (amended) |
| R2-ENGINE-2335 | static analysis | ● active |
| R2-ENGINE-2336 | static analysis | ● active (amended) |
| R2-ENGINE-2337 | static analysis | ● active (amended) |
| R2-ENGINE-2338 | static analysis | ● active (amended) |
| R2-ENGINE-2339 | static analysis | ● active (amended) |
| R2-ENGINE-2340 | static analysis | ● active (amended) |
| R2-ENGINE-2341 | static analysis | ● active (amended) |
| R2-ENGINE-2342 | static analysis | ● active (amended) |
| R2-ENGINE-2343 | static analysis | ● active (amended) |
| R2-ENGINE-2344 | static analysis | ● active (amended) |
| R2-ENGINE-2345 | static analysis | ● active |
| R2-ENGINE-2280 | static analysis | ● active (amended) |
| R2-ENGINE-2281 | static analysis | ● active |
| R2-ENGINE-2282 | static analysis | ● active (amended) |
| R2-ENGINE-2283 | static analysis | ● active (amended) |
| R2-ENGINE-2284 | static analysis | ● active (amended) |
| R2-ENGINE-2285 | static analysis | ● active (amended) |
| R2-ENGINE-2286 | mixed | ● active (amended) |
| R2-ENGINE-2287 | static analysis | ● active (amended) |
| R2-ENGINE-2288 | static analysis | ● active (amended) |
| R2-ENGINE-2289 | static analysis | ● active (amended) |
| R2-ENGINE-2290 | static analysis | ● active |
| R2-ENGINE-2291 | static analysis | ● active (amended) |
| R2-ENGINE-2292 | static analysis | ● active (amended) |
| R2-ENGINE-2293 | mixed | ● active |
| R2-ENGINE-2230 | static analysis | ● active (amended) |
| R2-ENGINE-2231 | static analysis | ● active (amended) |
| R2-ENGINE-2232 | static analysis | ● active |
| R2-ENGINE-2233 | static analysis | ● active (amended) |
| R2-ENGINE-2234 | static analysis | ● active (amended) |
| R2-ENGINE-2235 | static analysis | ● active (amended) |
| R2-ENGINE-2236 | static analysis | ● active |
| R2-ENGINE-2237 | static analysis | ● active (amended) |
| R2-ENGINE-2238 | static analysis | ● active (amended) |
| R2-ENGINE-2255 | static analysis | ● active (amended) |
| R2-ENGINE-2256 | static analysis | ● active |
| R2-ENGINE-2257 | static analysis | ● active (amended) |
| R2-ENGINE-2258 | static analysis | ● active |
| R2-ENGINE-2259 | static analysis | ● active (amended) |
| R2-ENGINE-2260 | static analysis | ● active |
| R2-ENGINE-2261 | static analysis | ● active (amended) |
| R2-ENGINE-2262 | static analysis | ● active |
| R2-ENGINE-2210 | static analysis | ● active |
| R2-ENGINE-2211 | static analysis | ● active (amended) |
| R2-ENGINE-2212 | static analysis | ● active |
| R2-ENGINE-2213 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-2214 | static analysis | ● active (amended) |
| R2-ENGINE-2190 | static analysis | ● active (amended) |
| R2-ENGINE-2191 | static analysis | ● active (amended) |
| R2-ENGINE-2192 | static analysis | ● active (amended) |
| R2-ENGINE-2193 | static analysis | ● active |
| R2-ENGINE-2194 | static analysis | ● active (amended) |
| R2-ENGINE-1920 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1921 | static analysis | ● active |
| R2-ENGINE-1922 | static analysis | ● active |
| R2-ENGINE-1923 | static analysis | ● active (amended) |
| R2-ENGINE-1924 | static analysis | ● active (amended) |
| R2-ENGINE-1925 | static analysis | ● active (amended) |
| R2-ENGINE-1926 | static analysis | ● active (amended) |
| R2-ENGINE-1927 | static analysis | ● active |
| R2-ENGINE-1928 | static analysis | ● active |
| R2-ENGINE-1929 | static analysis | ● active (amended) |
| R2-ENGINE-1930 | static analysis | ● active (amended) |
| R2-ENGINE-1931 | static analysis | ● active (amended) |
| R2-ENGINE-1960 | static analysis | ● active (amended) |
| R2-ENGINE-1961 | static analysis | ● active (amended) |
| R2-ENGINE-1962 | static analysis | ● active (amended) |
| R2-ENGINE-1963 | static analysis | ● active |
| R2-ENGINE-1964 | static analysis | ● active (amended) |
| R2-ENGINE-1965 | static analysis | ● active |
| R2-ENGINE-1966 | static analysis | ● active |
| R2-ENGINE-1967 | static analysis | ● active (amended) |
| R2-ENGINE-1968 | static analysis | ● active |
| R2-ENGINE-1969 | static analysis | ● active |
| R2-ENGINE-1970 | static analysis | ● active (amended) |
| R2-ENGINE-1980 | static analysis | ● active (amended) |
| R2-ENGINE-1981 | static analysis | ● active (amended) |
| R2-ENGINE-1982 | static analysis | ● active |
| R2-ENGINE-1983 | static analysis | ● active |
| R2-ENGINE-1984 | static analysis | ● active (amended) |
| R2-ENGINE-1985 | static analysis | ● active (amended) |
| R2-ENGINE-1986 | static analysis | ● active (amended) |
| R2-ENGINE-1987 | static analysis | ● active (amended) |
| R2-ENGINE-1988 | static analysis | ● active (amended) |
| R2-ENGINE-1989 | static analysis | ● active (amended) |
| R2-ENGINE-1990 | static analysis | ● active |
| R2-ENGINE-1991 | static analysis | ● active |
| R2-ENGINE-1992 | static analysis | ● active |
| R2-ENGINE-1993 | static analysis | ● active |
| R2-ENGINE-1994 | static analysis | ● active (amended) |
| R2-ENGINE-1995 | static analysis | ● active (amended) |
| R2-ENGINE-1940 | static analysis | ● active |
| R2-ENGINE-1941 | static analysis | ● active (amended) |
| R2-ENGINE-1942 | static analysis | ● active (amended) |
| R2-ENGINE-1943 | static analysis | ● active (amended) |
| R2-ENGINE-1944 | static analysis | ● active (amended) |
| R2-ENGINE-2000 | static analysis | ● active |
| R2-ENGINE-2001 | static analysis | ● active |
| R2-ENGINE-2002 | static analysis | ● active (amended) |
| R2-ENGINE-2003 | static analysis | ● active |
| R2-ENGINE-2004 | static analysis | ● active |
| R2-ENGINE-2005 | static analysis | ● active |
| R2-ENGINE-2006 | mixed | ● active |
| R2-ENGINE-2007 | static analysis | ● active |
| R2-ENGINE-2008 | static analysis | ● active (amended) |
| R2-ENGINE-2009 | static analysis | ● active |
| R2-ENGINE-2010 | static analysis | ● active |
| R2-ENGINE-2011 | static analysis | ● active |
| R2-ENGINE-2020 | static analysis | ● active |
| R2-ENGINE-2021 | static analysis | ● active (amended) |
| R2-ENGINE-2022 | static analysis | ● active (amended) |
| R2-ENGINE-2023 | static analysis | ● active (amended) |
| R2-ENGINE-2024 | static analysis | ● active |
| R2-ENGINE-2025 | static analysis | ● active (amended) |
| R2-ENGINE-2026 | static analysis | ● active (amended) |
| R2-ENGINE-2027 | static analysis | ● active |
| R2-ENGINE-2028 | static analysis | ● active (amended) |
| R2-ENGINE-2029 | static analysis | ● active (amended) |
| R2-ENGINE-1908 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1909 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1910 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1911 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1912 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1913 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1892 | static analysis | ● active |
| R2-ENGINE-1893 | static analysis | ● active (amended) |
| R2-ENGINE-1894 | static analysis | ● active |
| R2-ENGINE-1895 | static analysis | ● active (amended) |
| R2-ENGINE-1896 | static analysis | ● active (amended) |
| R2-ENGINE-1897 | static analysis | ● active |
| R2-ENGINE-1898 | static analysis | ● active (amended) |
| R2-ENGINE-1824 | static analysis | ● active (amended) |
| R2-ENGINE-1825 | static analysis | ● active (amended) |
| R2-ENGINE-1826 | static analysis | ● active (amended) |
| R2-ENGINE-1827 | static analysis | ● active (amended) |
| R2-ENGINE-1828 | static analysis | ● active (amended) |
| R2-ENGINE-1829 | static analysis | ● active (amended) |
| R2-ENGINE-1830 | static analysis | ● active (amended) |
| R2-ENGINE-1831 | static analysis | ● active (amended) |
| R2-ENGINE-1510 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1511 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1512 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1513 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1514 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1470 | static analysis | ● active (amended) |
| R2-ENGINE-1471 | static analysis | ● active (amended) |
| R2-ENGINE-1472 | static analysis | ● active (amended) |
| R2-ENGINE-1760 | static analysis | ● active (amended) |
| R2-ENGINE-1761 | static analysis | ● active (amended) |
| R2-ENGINE-1762 | static analysis | ● active (amended) |
| R2-ENGINE-1763 | static analysis | ● active (amended) |
| R2-ENGINE-1764 | static analysis | ● active (amended) |
| R2-ENGINE-1765 | static analysis | ● active (amended) |
| R2-ENGINE-1766 | static analysis | ● active (amended) |
| R2-ENGINE-1767 | static analysis | ● active (amended) |
| R2-ENGINE-997 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-998 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-999 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1000 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1001 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1002 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1003 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1004 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1005 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1006 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1007 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1008 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1009 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1010 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1011 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1016 | static analysis | ● active (amended) |
| R2-ENGINE-1017 | static analysis | ● active |
| R2-ENGINE-1018 | static analysis | ● active |
| R2-ENGINE-1019 | static analysis | ● active |
| R2-ENGINE-1020 | static analysis | ● active |
| R2-ENGINE-1021 | static analysis | ● active (amended) |
| R2-ENGINE-1022 | static analysis | ● active |
| R2-ENGINE-1040 | static analysis | ● active (amended) |
| R2-ENGINE-1041 | static analysis | ● active |
| R2-ENGINE-1042 | static analysis | ● active |
| R2-ENGINE-1043 | static analysis | ● active |
| R2-ENGINE-1044 | static analysis | ● active |
| R2-ENGINE-1045 | static analysis | ● active (amended) |
| R2-ENGINE-1072 | static analysis | ● active |
| R2-ENGINE-1073 | static analysis | ● active |
| R2-ENGINE-1074 | static analysis | ● active |
| R2-ENGINE-1075 | static analysis | ● active |
| R2-ENGINE-1076 | static analysis | ● active (amended) |
| R2-ENGINE-1077 | static analysis | ● active |
| R2-ENGINE-1078 | static analysis | ● active (amended) |
| R2-ENGINE-991 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-992 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-993 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-994 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-995 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-996 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-985 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-986 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-987 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-988 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-989 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-990 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-979 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-980 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-981 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-982 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-983 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-984 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-001 | mixed | ● active |
| R2-ENGINE-002 | mixed | ● active |
| R2-ENGINE-003 | mixed | ● active (amended, partially retracted) |
| R2-ENGINE-004 | mixed | ● active |
| R2-ENGINE-005 | mixed | ● active (amended, partially retracted) |
| R2-ENGINE-006 | mixed | ● active (amended, partially retracted) |
| R2-ENGINE-007 | mixed | ● active (amended, partially retracted) |
| R2-ENGINE-008 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-009 | mixed | ● active (amended) |
| R2-ENGINE-010 | mixed | ● active |
| R2-ENGINE-011 | mixed | ● active |
| R2-ENGINE-017 | static analysis | ● active (amended) |
| R2-ENGINE-018 | static analysis | ● active (amended) |
| R2-ENGINE-019 | mixed | ● active |
| R2-ENGINE-020 | static analysis | ● active (amended) |
| R2-ENGINE-021 | static analysis | ● active (amended) |
| R2-ENGINE-022 | static analysis | ● active |
| R2-ENGINE-023 | mixed | ● active |
| R2-ENGINE-024 | static analysis | ● active (partially retracted, amended) |
| R2-ENGINE-025 | static analysis | ● active (amended) |
| R2-ENGINE-026 | static analysis | ● active (partially retracted, amended) |
| R2-ENGINE-027 | static analysis | ● active (amended) |
| R2-ENGINE-028 | static analysis | ● active (amended) |
| R2-ENGINE-029 | static analysis | ● active (amended) |
| R2-ENGINE-030 | static analysis | ● active (amended) |
| R2-ENGINE-031 | static analysis | ● active (amended) |
| R2-ENGINE-032 | static analysis | ● active (amended) |
| R2-ENGINE-033 | static analysis | ● active |
| R2-ENGINE-034 | static analysis | ● active |
| R2-ENGINE-035 | static analysis | ● active |
| R2-ENGINE-036 | mixed | ● active |
| R2-ENGINE-037 | static analysis | ● active (amended) |
| R2-ENGINE-038 | static analysis | ● active (amended) |
| R2-ENGINE-039 | mixed | ● active |
| R2-ENGINE-040 | static analysis | ● active (amended) |
| R2-ENGINE-041 | mixed | ● active |
| R2-ENGINE-042 | static analysis | ● active (amended) |
| R2-ENGINE-043 | static analysis | ● active (amended) |
| R2-ENGINE-044 | static analysis | ● active (amended) |
| R2-ENGINE-045 | static analysis | ● active |
| R2-ENGINE-046 | static analysis | ✔ promoted (amended, partially retracted) |
| R2-ENGINE-047 | static analysis | ● active |
| R2-ENGINE-048 | static analysis | ● active |
| R2-ENGINE-053 | static analysis | ● active |
| R2-ENGINE-054 | static analysis | ● active (amended) |
| R2-ENGINE-055 | static analysis | ● active |
| R2-ENGINE-056 | static analysis | ● active |
| R2-ENGINE-057 | static analysis | ● active (amended) |
| R2-ENGINE-058 | static analysis | ● active (amended) |
| R2-ENGINE-059 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-060 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-049 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-050 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-051 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-052 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-069 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-070 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-071 | static analysis | ✔ promoted |
| R2-ENGINE-072 | static analysis | ✔ promoted |
| R2-ENGINE-073 | mixed | ● active (partially retracted) |
| R2-ENGINE-074 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-075 | mixed | ● active (amended) |
| R2-ENGINE-076 | mixed | ● active |
| R2-ENGINE-077 | static analysis | ● active |
| R2-ENGINE-085 | static analysis | ✔ promoted |
| R2-ENGINE-086 | static analysis | ✔ promoted |
| R2-ENGINE-087 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-093 | static analysis | ● active (amended) |
| R2-ENGINE-094 | static analysis | ● active |
| R2-ENGINE-095 | static analysis | ● active (amended) |
| R2-ENGINE-096 | static analysis | ● active (amended) |
| R2-ENGINE-097 | static analysis | ● active (amended) |
| R2-ENGINE-105 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-106 | static analysis | ● active (amended) |
| R2-ENGINE-107 | static analysis | ● active (amended) |
| R2-ENGINE-108 | static analysis | ● active (amended) |
| R2-ENGINE-123 | static analysis | ✔ promoted |
| R2-ENGINE-124 | static analysis | ✔ promoted |
| R2-ENGINE-125 | static analysis | ✔ promoted |
| R2-ENGINE-126 | mixed | ✔ promoted |
| R2-ENGINE-127 | mixed | ✔ promoted |
| R2-ENGINE-135 | mixed | ● active |
| R2-ENGINE-136 | static analysis | ● active |
| R2-ENGINE-137 | static analysis | ● active |
| R2-ENGINE-138 | static analysis | ● active |
| R2-ENGINE-139 | static analysis | ● active |
| R2-ENGINE-140 | static analysis | ● active |
| R2-ENGINE-141 | mixed | ● active |
| R2-ENGINE-143 | static analysis | ● active |
| R2-ENGINE-144 | static analysis | ● active |
| R2-ENGINE-145 | static analysis | ● active |
| R2-ENGINE-146 | static analysis | ● active (amended) |
| R2-ENGINE-147 | static analysis | ● active (amended) |
| R2-ENGINE-148 | mixed | ● active (amended) |
| R2-ENGINE-149 | static analysis | ● active (amended) |
| R2-ENGINE-150 | static analysis | ● active |
| R2-ENGINE-159 | static analysis | ● active (amended) |
| R2-ENGINE-160 | static analysis | ● active |
| R2-ENGINE-161 | static analysis | ● active (amended) |
| R2-ENGINE-151 | static analysis | ✔ promoted |
| R2-ENGINE-152 | static analysis | ✔ promoted |
| R2-ENGINE-153 | static analysis | ✔ promoted |
| R2-ENGINE-154 | static analysis | ✔ promoted |
| R2-ENGINE-155 | static analysis | ✔ promoted |
| R2-ENGINE-156 | static analysis | ✔ promoted |
| R2-ENGINE-157 | static analysis | ✔ promoted |
| R2-ENGINE-158 | mixed | ✔ promoted |
| R2-ENGINE-167 | static analysis | ● active |
| R2-ENGINE-168 | static analysis | ● active |
| R2-ENGINE-191 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-192 | static analysis | ✔ promoted |
| R2-ENGINE-199 | static analysis | ✔ promoted |
| R2-ENGINE-200 | static analysis | ✔ promoted |
| R2-ENGINE-207 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-208 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-209 | static analysis | ✔ promoted |
| R2-ENGINE-210 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-215 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-216 | static analysis | ✔ promoted |
| R2-ENGINE-217 | static analysis | ✔ promoted |
| R2-ENGINE-218 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-219 | static analysis | ✔ promoted |
| R2-ENGINE-220 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-221 | static analysis | ✔ promoted |
| R2-ENGINE-223 | static analysis | ✔ promoted |
| R2-ENGINE-224 | static analysis | ✔ promoted |
| R2-ENGINE-225 | static analysis | ✔ promoted |
| R2-ENGINE-226 | static analysis | ✔ promoted |
| R2-ENGINE-227 | static analysis | ✔ promoted |
| R2-ENGINE-228 | static analysis | ✔ promoted |
| R2-ENGINE-229 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-230 | static analysis | ✔ promoted |
| R2-ENGINE-231 | static analysis | ● active (branch candidate) |
| R2-ENGINE-232 | static analysis | ● active (branch candidate) |
| R2-ENGINE-233 | static analysis | ● active (branch candidate, partially retracted) |
| R2-ENGINE-234 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-235 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-236 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-237 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-238 | static analysis | ● active (branch candidate, partially retracted) |
| R2-ENGINE-239 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-240 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-241 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-242 | static analysis | ● active (branch candidate) |
| R2-ENGINE-243 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-244 | static analysis | ● active (branch candidate) |
| R2-ENGINE-245 | static analysis | ● active (branch candidate) |
| R2-ENGINE-246 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-247 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-248 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-249 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-250 | static analysis | ● active (partially retracted, branch candidate) |
| R2-ENGINE-251 | static analysis | ● active (branch candidate) |
| R2-ENGINE-252 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-253 | static analysis | ● active (branch candidate) |
| R2-ENGINE-254 | static analysis | ● active (branch candidate) |
| R2-ENGINE-255 | static analysis | ● active (branch candidate) |
| R2-ENGINE-256 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-257 | static analysis | ● active (branch candidate) |
| R2-ENGINE-258 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-259 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-260 | static analysis | ● active (branch candidate) |
| R2-ENGINE-263 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-264 | static analysis | ● active (branch candidate) |
| R2-ENGINE-265 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-266 | static analysis | ● active (amended, branch candidate, partially retracted) |
| R2-ENGINE-267 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-268 | static analysis | ● active (branch candidate) |
| R2-ENGINE-269 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-270 | static analysis | ● active (branch candidate) |
| R2-ENGINE-271 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-272 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-273 | static analysis | ● active (branch candidate) |
| R2-ENGINE-274 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-275 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-277 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-278 | static analysis | ● active (branch candidate) |
| R2-ENGINE-279 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-280 | static analysis | ● active (branch candidate) |
| R2-ENGINE-281 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-283 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-284 | static analysis | ● active (branch candidate) |
| R2-ENGINE-285 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-286 | static analysis | ● active (branch candidate) |
| R2-ENGINE-287 | static analysis | ● active (branch candidate) |
| R2-ENGINE-288 | static analysis | ● active (branch candidate) |
| R2-ENGINE-289 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-290 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-295 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-296 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-297 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-298 | static analysis | ● active (branch candidate) |
| R2-ENGINE-299 | static analysis | ● active (branch candidate) |
| R2-ENGINE-300 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-301 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-302 | static analysis | ● active (branch candidate) |
| R2-ENGINE-303 | static analysis | ● active (branch candidate) |
| R2-ENGINE-304 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-305 | static analysis | ● active (branch candidate) |
| R2-ENGINE-306 | static analysis | ● active (branch candidate) |
| R2-ENGINE-307 | static analysis | ● active (branch candidate) |
| R2-ENGINE-308 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-309 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-310 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-311 | static analysis | ● active (branch candidate) |
| R2-ENGINE-312 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-313 | static analysis | ● active (branch candidate) |
| R2-ENGINE-314 | static analysis | ● active (branch candidate) |
| R2-ENGINE-319 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-320 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-321 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-322 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-323 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-324 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-327 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-328 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-329 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-330 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-331 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-332 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-333 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-334 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-335 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-336 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-337 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-338 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-339 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-340 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-341 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-343 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-344 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-353 | static analysis | ● active (branch candidate) |
| R2-ENGINE-354 | static analysis | ● active (branch candidate) |
| R2-ENGINE-345 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-346 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-347 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-348 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-349 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-350 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-351 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-359 | static analysis | ✔ promoted (amended, branch candidate, partially retracted) |
| R2-ENGINE-360 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-361 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-362 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-363 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-364 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-365 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-366 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-367 | static analysis | ● active (branch candidate) |
| R2-ENGINE-368 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-369 | static analysis | ● active (branch candidate) |
| R2-ENGINE-373 | static analysis | ● active (branch candidate) |
| R2-ENGINE-374 | static analysis | ● active (branch candidate) |
| R2-ENGINE-375 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-378 | mixed | ● active (branch candidate, amended) |
| R2-ENGINE-379 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-380 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-381 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-382 | static analysis | ● active (branch candidate) |
| R2-ENGINE-384 | static analysis | ● active (branch candidate) |
| R2-ENGINE-385 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-386 | static analysis | ● active (branch candidate) |
| R2-ENGINE-387 | static analysis | ● active (branch candidate) |
| R2-ENGINE-388 | static analysis | ● active (branch candidate) |
| R2-ENGINE-389 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-390 | static analysis | ● active (amended) |
| R2-ENGINE-391 | static analysis | ● active (amended) |
| R2-ENGINE-392 | static analysis | ● active (amended) |
| R2-ENGINE-393 | static analysis | ● active (amended) |
| R2-ENGINE-394 | static analysis | ● active (amended) |
| R2-ENGINE-395 | mixed | ● active |
| R2-ENGINE-396 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-397 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-398 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-399 | static analysis | ✔ promoted (partially retracted, branch candidate) |
| R2-ENGINE-400 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-401 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-402 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-403 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-404 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-405 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-406 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-407 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-410 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-411 | static analysis | ● active (branch candidate) |
| R2-ENGINE-412 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-413 | static analysis | ● active (branch candidate) |
| R2-ENGINE-414 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-418 | static analysis | ● active |
| R2-ENGINE-419 | static analysis | ● active |
| R2-ENGINE-420 | static analysis | ● active |
| R2-ENGINE-421 | static analysis | ● active |
| R2-ENGINE-422 | static analysis | ● active (amended) |
| R2-ENGINE-423 | static analysis | ● active (amended) |
| R2-ENGINE-424 | mixed | ● active (amended) |
| R2-ENGINE-425 | static analysis | ● active |
| R2-ENGINE-428 | static analysis | ● active |
| R2-ENGINE-429 | static analysis | ● active (amended) |
| R2-ENGINE-430 | static analysis | ● active |
| R2-ENGINE-431 | static analysis | ● active (amended) |
| R2-ENGINE-432 | static analysis | ● active (amended) |
| R2-ENGINE-433 | static analysis | ● active (amended) |
| R2-ENGINE-434 | static analysis | ● active (amended) |
| R2-ENGINE-435 | mixed | ● active |
| R2-ENGINE-462 | static analysis | ● active (amended) |
| R2-ENGINE-463 | static analysis | ● active (amended) |
| R2-ENGINE-464 | static analysis | ● active (amended) |
| R2-ENGINE-465 | static analysis | ● active |
| R2-ENGINE-466 | static analysis | ● active |
| R2-ENGINE-436 | static analysis | ● active (amended) |
| R2-ENGINE-437 | static analysis | ● active (amended) |
| R2-ENGINE-438 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-439 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-440 | static analysis | ● active (amended) |
| R2-ENGINE-441 | static analysis | ● active (amended) |
| R2-ENGINE-442 | static analysis | ● active (amended) |
| R2-ENGINE-443 | static analysis | ● active (amended) |
| R2-ENGINE-444 | static analysis | ● active (amended) |
| R2-ENGINE-445 | static analysis | ● active (amended) |
| R2-ENGINE-446 | static analysis | ● active (amended) |
| R2-ENGINE-447 | static analysis | ● active (amended) |
| R2-ENGINE-448 | static analysis | ● active (amended) |
| R2-ENGINE-449 | static analysis | ● active (amended) |
| R2-ENGINE-452 | static analysis | ● active (amended) |
| R2-ENGINE-453 | static analysis | ● active (amended) |
| R2-ENGINE-454 | static analysis | ● active (partially retracted, amended) |
| R2-ENGINE-455 | static analysis | ● active (amended) |
| R2-ENGINE-456 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-457 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-458 | static analysis | ● active (amended) |
| R2-ENGINE-459 | static analysis | ● active (amended) |
| R2-ENGINE-470 | static analysis | ● active (amended) |
| R2-ENGINE-471 | static analysis | ● active (amended) |
| R2-ENGINE-472 | static analysis | ● active (amended) |
| R2-ENGINE-473 | static analysis | ● active |
| R2-ENGINE-474 | static analysis | ● active (amended) |
| R2-ENGINE-475 | static analysis | ● active |
| R2-ENGINE-477 | static analysis | ● active |
| R2-ENGINE-478 | static analysis | ● active (amended) |
| R2-ENGINE-479 | static analysis | ● active (amended) |
| R2-ENGINE-480 | static analysis | ● active (amended) |
| R2-ENGINE-481 | static analysis | ● active |
| R2-ENGINE-482 | static analysis | ● active (amended) |
| R2-ENGINE-483 | static analysis | ● active (amended) |
| R2-ENGINE-493 | static analysis | ● active |
| R2-ENGINE-494 | static analysis | ● active |
| R2-ENGINE-495 | static analysis | ● active |
| R2-ENGINE-496 | static analysis | ● active (amended) |
| R2-ENGINE-497 | static analysis | ● active (amended) |
| R2-ENGINE-498 | mixed | ● active |
| R2-ENGINE-499 | mixed | ● active |
| R2-ENGINE-485 | static analysis | ● active |
| R2-ENGINE-486 | static analysis | ● active (amended) |
| R2-ENGINE-487 | static analysis | ● active (amended) |
| R2-ENGINE-488 | static analysis | ● active (amended) |
| R2-ENGINE-489 | static analysis | ● active (amended) |
| R2-ENGINE-490 | static analysis | ● active |
| R2-ENGINE-491 | static analysis | ● active |
| R2-ENGINE-501 | static analysis | ● active (amended) |
| R2-ENGINE-502 | static analysis | ● active (amended) |
| R2-ENGINE-503 | static analysis | ● active (amended) |
| R2-ENGINE-504 | static analysis | ● active (amended) |
| R2-ENGINE-505 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-506 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-507 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-508 | static analysis | ● active |
| R2-ENGINE-509 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-510 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-511 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-512 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-513 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-517 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-518 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-519 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-520 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-521 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-523 | static analysis | ● active (amended) |
| R2-ENGINE-524 | static analysis | ● active (amended) |
| R2-ENGINE-525 | static analysis | ● active (amended) |
| R2-ENGINE-526 | static analysis | ● active (amended) |
| R2-ENGINE-527 | static analysis | ● active (amended) |
| R2-ENGINE-529 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-530 | static analysis | ● active (amended) |
| R2-ENGINE-531 | static analysis | ● active (amended) |
| R2-ENGINE-532 | static analysis | ● active (amended) |
| R2-ENGINE-533 | static analysis | ● active |
| R2-ENGINE-535 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-536 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-537 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-538 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-539 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-541 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-542 | static analysis | ● active (amended) |
| R2-ENGINE-543 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-544 | static analysis | ● active (amended) |
| R2-ENGINE-545 | static analysis | ● active (amended) |
| R2-ENGINE-546 | static analysis | ● active (amended) |
| R2-ENGINE-547 | static analysis | ● active (amended) |
| R2-ENGINE-548 | static analysis | ● active |
| R2-ENGINE-549 | static analysis | ● active (amended) |
| R2-ENGINE-553 | static analysis | ● active |
| R2-ENGINE-554 | static analysis | ● active (amended) |
| R2-ENGINE-555 | static analysis | ● active (amended) |
| R2-ENGINE-556 | static analysis | ● active (amended) |
| R2-ENGINE-557 | static analysis | ● active (amended) |
| R2-ENGINE-558 | static analysis | ● active (amended) |
| R2-ENGINE-559 | static analysis | ● active |
| R2-ENGINE-560 | static analysis | ● active (amended) |
| R2-ENGINE-561 | static analysis | ● active (amended) |
| R2-ENGINE-563 | mixed | ● active |
| R2-ENGINE-564 | mixed | ● active |
| R2-ENGINE-565 | mixed | ● active (amended) |
| R2-ENGINE-566 | mixed | ● active |
| R2-ENGINE-567 | mixed | ● active (amended) |
| R2-ENGINE-568 | mixed | ● active |
| R2-ENGINE-569 | mixed | ● active (amended) |
| R2-ENGINE-570 | mixed | ● active |
| R2-ENGINE-571 | mixed | ● active |
| R2-ENGINE-572 | static analysis | ● active (amended) |
| R2-ENGINE-573 | mixed | ● active |
| R2-ENGINE-574 | mixed | ● active |
| R2-ENGINE-575 | mixed | ● active |
| R2-ENGINE-576 | mixed | ● active |
| R2-ENGINE-577 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-578 | static analysis | ● active |
| R2-ENGINE-579 | mixed | ● active |
| R2-ENGINE-580 | mixed | ● active |
| R2-ENGINE-581 | static analysis | ● active (amended) |
| R2-ENGINE-582 | static analysis | ● active (amended) |
| R2-ENGINE-583 | static analysis | ● active (amended) |
| R2-ENGINE-584 | static analysis | ● active |
| R2-ENGINE-587 | observation | ● active |
| R2-ENGINE-588 | observation | ● active |
| R2-ENGINE-593 | observation | ● active (amended) |
| R2-ENGINE-601 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-602 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-603 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-604 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-605 | static analysis | ✔ promoted (amended, partially retracted, branch candidate) |
| R2-ENGINE-606 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-607 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-608 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-609 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-613 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-614 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-615 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-616 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-617 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-618 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-619 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-620 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-621 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-623 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-624 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-625 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-626 | static analysis | ● active (branch candidate) |
| R2-ENGINE-627 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-628 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-629 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-630 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-631 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-633 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-634 | static analysis | ● active (branch candidate) |
| R2-ENGINE-635 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-636 | static analysis | ● active (branch candidate) |
| R2-ENGINE-637 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-643 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-644 | static analysis | ● active (branch candidate) |
| R2-ENGINE-645 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-646 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-647 | static analysis | ● active (branch candidate) |
| R2-ENGINE-648 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-649 | static analysis | ● active (branch candidate) |
| R2-ENGINE-651 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-652 | static analysis | ● active (branch candidate) |
| R2-ENGINE-653 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-654 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-655 | static analysis | ● active (branch candidate) |
| R2-ENGINE-659 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-660 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-661 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-662 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-663 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-664 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-665 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-667 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-668 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-669 | static analysis | ● active (branch candidate) |
| R2-ENGINE-670 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-671 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-672 | static analysis | ● active (branch candidate) |
| R2-ENGINE-673 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-674 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-675 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-676 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-677 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-685 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-686 | static analysis | ● active (branch candidate) |
| R2-ENGINE-687 | static analysis | ● active (branch candidate) |
| R2-ENGINE-688 | static analysis | ● active (branch candidate) |
| R2-ENGINE-689 | static analysis | ● active (branch candidate) |
| R2-ENGINE-679 | mixed | ● active (branch candidate) |
| R2-ENGINE-680 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-681 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-682 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-683 | static analysis | ● active (branch candidate) |
| R2-ENGINE-691 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-692 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-693 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-694 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-695 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-696 | static analysis | ● active (branch candidate) |
| R2-ENGINE-697 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-698 | static analysis | ● active (branch candidate) |
| R2-ENGINE-699 | static analysis | ● active (branch candidate) |
| R2-ENGINE-700 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-701 | static analysis | ● active (branch candidate) |
| R2-ENGINE-702 | static analysis | ● active (branch candidate) |
| R2-ENGINE-703 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-704 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-705 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-706 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-707 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-708 | static analysis | ● active (branch candidate) |
| R2-ENGINE-709 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-710 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-711 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-712 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-713 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-714 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-715 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-717 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-718 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-719 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-720 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-721 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-722 | static analysis | ● active (branch candidate) |
| R2-ENGINE-723 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-724 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-729 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-730 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-731 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-732 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-733 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-739 | static analysis | ✔ promoted (amended, partially retracted, branch candidate) |
| R2-ENGINE-740 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-741 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-742 | static analysis | ● active (branch candidate) |
| R2-ENGINE-743 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-744 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-745 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-746 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-753 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-754 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-755 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-756 | static analysis | ● active (branch candidate) |
| R2-ENGINE-758 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-759 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-760 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-761 | static analysis | ● active (branch candidate) |
| R2-ENGINE-748 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-749 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-750 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-751 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-752 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-762 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-763 | static analysis | ● active (branch candidate) |
| R2-ENGINE-766 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-767 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-768 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-772 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-773 | static analysis | ● active (branch candidate) |
| R2-ENGINE-774 | static analysis | ● active (branch candidate) |
| R2-ENGINE-775 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-776 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-777 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-778 | static analysis | ● active (branch candidate) |
| R2-ENGINE-780 | static analysis | ● active (branch candidate) |
| R2-ENGINE-781 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-782 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-783 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-788 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-789 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-790 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-791 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-784 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-785 | static analysis | ● active (branch candidate) |
| R2-ENGINE-786 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-792 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-793 | static analysis | ● active (branch candidate) |
| R2-ENGINE-794 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-795 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-796 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-797 | static analysis | ● active (branch candidate) |
| R2-ENGINE-798 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-799 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-800 | static analysis | ● active (branch candidate) |
| R2-ENGINE-801 | mixed | ● active (branch candidate) |
| R2-ENGINE-802 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-803 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-804 | static analysis | ✔ promoted (branch candidate, partially retracted, amended) |
| R2-ENGINE-805 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-806 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-807 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-808 | static analysis | ● active (amended) |
| R2-ENGINE-809 | static analysis | ● active (amended) |
| R2-ENGINE-810 | static analysis | ● active (amended) |
| R2-ENGINE-811 | static analysis | ● active (amended) |
| R2-ENGINE-812 | static analysis | ● active (amended) |
| R2-ENGINE-813 | static analysis | ● active |
| R2-ENGINE-814 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-815 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-816 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-817 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-818 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-819 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-820 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-821 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-822 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-823 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-824 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-826 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-827 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-828 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-829 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-830 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-831 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-832 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-833 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-834 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-835 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-836 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-837 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-838 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-839 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-840 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-841 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-842 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-843 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-844 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-845 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-846 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-847 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-848 | mixed | ● active (branch candidate) |
| R2-ENGINE-849 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-850 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-851 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-852 | static analysis | ● active (branch candidate) |
| R2-ENGINE-853 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-854 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-857 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-858 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-861 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-862 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-863 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-864 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-865 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-866 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-867 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-868 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-869 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-870 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-888 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-889 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-890 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-891 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-892 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-893 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-894 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-895 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-896 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-900 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-901 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-902 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-903 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-904 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-905 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-906 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-907 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-908 | static analysis | ● active (branch candidate) |
| R2-ENGINE-909 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-910 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-911 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-912 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-913 | static analysis | ● active (branch candidate) |
| R2-ENGINE-914 | static analysis | ● active (branch candidate) |
| R2-ENGINE-915 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-916 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-917 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-918 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-919 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-920 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-921 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-926 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-927 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-928 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-929 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-930 | static analysis | ✔ promoted (amended, partially retracted, branch candidate) |
| R2-ENGINE-931 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-932 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-933 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-936 | static analysis | ● active (branch candidate) |
| R2-ENGINE-937 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-940 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-941 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-942 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-943 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-950 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-951 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-952 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-953 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-871 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-872 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-873 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-874 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-875 | static analysis | ● active (branch candidate) |
| R2-ENGINE-876 | static analysis | ● active (branch candidate) |
| R2-ENGINE-877 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-878 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-879 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-880 | static analysis | ● active (branch candidate) |
| R2-ENGINE-881 | static analysis | ● active (branch candidate) |
| R2-ENGINE-882 | static analysis | ● active (branch candidate) |
| R2-ENGINE-883 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-884 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-946 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-947 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-948 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-949 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-955 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-956 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-957 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-958 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-959 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-960 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-961 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-962 | static analysis | ● active (branch candidate) |
| R2-ENGINE-963 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-964 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-965 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-966 | mixed | ✔ promoted (branch candidate, partially retracted) |
| R2-ENGINE-975 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-976 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-977 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-978 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1012 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1013 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-967 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-968 | mixed | ✔ promoted |
| R2-ENGINE-969 | mixed | ✔ promoted (amended) |
| R2-ENGINE-970 | mixed | ✔ promoted |
| R2-ENGINE-971 | mixed | ✔ promoted (amended) |
| R2-ENGINE-972 | static analysis | ✔ promoted |
| R2-ENGINE-973 | mixed | ✔ promoted |
| R2-ENGINE-974 | mixed | ✔ promoted |
| R2-ENGINE-1064 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1065 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1066 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1067 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1088 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1089 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1090 | mixed | ● active (branch candidate) |
| R2-ENGINE-1094 | mixed | ✔ promoted (amended, partially retracted, branch candidate) |
| R2-ENGINE-1095 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1096 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1097 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1098 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1099 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1156 | static analysis | ● active |
| R2-ENGINE-1157 | static analysis | ● active (amended) |
| R2-ENGINE-1158 | static analysis | ● active (amended) |
| R2-ENGINE-1159 | static analysis | ● active |
| R2-ENGINE-1104 | static analysis | ● active |
| R2-ENGINE-1105 | static analysis | ● active |
| R2-ENGINE-1106 | static analysis | ● active (amended) |
| R2-ENGINE-1107 | static analysis | ● active |
| R2-ENGINE-1108 | static analysis | ● active (amended) |
| R2-ENGINE-1109 | static analysis | ● active |
| R2-ENGINE-1110 | static analysis | ● active (amended) |
| R2-ENGINE-1111 | static analysis | ● active (amended) |
| R2-ENGINE-1112 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1113 | static analysis | ● active |
| R2-ENGINE-1114 | static analysis | ● active (amended) |
| R2-ENGINE-1115 | static analysis | ● active |
| R2-ENGINE-1120 | static analysis | ● active (amended) |
| R2-ENGINE-1121 | static analysis | ● active (amended) |
| R2-ENGINE-1122 | static analysis | ● active (amended) |
| R2-ENGINE-1123 | static analysis | ● active (amended) |
| R2-ENGINE-1124 | static analysis | ● active (amended) |
| R2-ENGINE-1125 | static analysis | ● active (amended) |
| R2-ENGINE-1126 | static analysis | ● active |
| R2-ENGINE-1127 | static analysis | ● active (amended) |
| R2-ENGINE-1128 | static analysis | ● active |
| R2-ENGINE-1129 | static analysis | ● active (amended) |
| R2-ENGINE-1136 | static analysis | ● active (amended) |
| R2-ENGINE-1137 | static analysis | ● active (amended) |
| R2-ENGINE-1138 | static analysis | ● active (amended) |
| R2-ENGINE-1139 | static analysis | ● active |
| R2-ENGINE-1140 | static analysis | ● active |
| R2-ENGINE-1141 | static analysis | ● active (amended) |
| R2-ENGINE-1142 | static analysis | ● active (amended) |
| R2-ENGINE-1143 | static analysis | ● active |
| R2-ENGINE-1144 | static analysis | ● active (amended) |
| R2-ENGINE-1148 | static analysis | ● active (amended) |
| R2-ENGINE-1149 | static analysis | ● active |
| R2-ENGINE-1150 | static analysis | ● active (amended) |
| R2-ENGINE-1151 | static analysis | ● active |
| R2-ENGINE-1152 | static analysis | ● active (amended) |
| R2-ENGINE-1172 | static analysis | ● active (amended) |
| R2-ENGINE-1173 | static analysis | ● active |
| R2-ENGINE-1174 | static analysis | ● active (amended) |
| R2-ENGINE-1175 | static analysis | ● active |
| R2-ENGINE-1176 | static analysis | ● active (amended) |
| R2-ENGINE-1178 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1179 | static analysis | ● active (amended) |
| R2-ENGINE-1180 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1181 | static analysis | ● active (amended) |
| R2-ENGINE-1182 | static analysis | ● active (amended) |
| R2-ENGINE-1183 | static analysis | ● active (amended) |
| R2-ENGINE-1184 | static analysis | ● active (amended) |
| R2-ENGINE-1185 | static analysis | ● active (amended) |
| R2-ENGINE-1186 | static analysis | ● active |
| R2-ENGINE-1188 | static analysis | ● active (amended) |
| R2-ENGINE-1189 | static analysis | ● active |
| R2-ENGINE-1190 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1191 | static analysis | ● active (amended) |
| R2-ENGINE-1192 | static analysis | ● active (amended) |
| R2-ENGINE-1193 | static analysis | ● active |
| R2-ENGINE-1194 | static analysis | ● active |
| R2-ENGINE-1195 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1198 | static analysis | ● active (amended) |
| R2-ENGINE-1199 | static analysis | ● active (amended) |
| R2-ENGINE-1200 | static analysis | ● active (amended) |
| R2-ENGINE-1201 | static analysis | ● active |
| R2-ENGINE-1202 | static analysis | ● active |
| R2-ENGINE-1203 | mixed | ● active |
| R2-ENGINE-1204 | static analysis | ● active |
| R2-ENGINE-1205 | static analysis | ● active (amended) |
| R2-ENGINE-1206 | static analysis | ● active (amended) |
| R2-ENGINE-1207 | static analysis | ● active (amended) |
| R2-ENGINE-1208 | static analysis | ● active (amended) |
| R2-ENGINE-1209 | static analysis | ● active (amended) |
| R2-ENGINE-1212 | static analysis | ● active (amended) |
| R2-ENGINE-1213 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1214 | static analysis | ● active (amended) |
| R2-ENGINE-1215 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1216 | static analysis | ● active (amended) |
| R2-ENGINE-1220 | static analysis | ● active (amended) |
| R2-ENGINE-1221 | static analysis | ● active (amended) |
| R2-ENGINE-1222 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1164 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-1165 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-1166 | static analysis | ✔ promoted |
| R2-ENGINE-1167 | static analysis | ✔ promoted |
| R2-ENGINE-1168 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-1169 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-1170 | static analysis | ✔ promoted |
| R2-ENGINE-1171 | mixed | ✔ promoted |
| R2-ENGINE-1228 | static analysis | ● active |
| R2-ENGINE-1229 | static analysis | ● active (amended) |
| R2-ENGINE-1230 | static analysis | ● active (amended) |
| R2-ENGINE-1231 | static analysis | ● active (amended) |
| R2-ENGINE-1232 | static analysis | ● active (amended) |
| R2-ENGINE-1236 | static analysis | ● active (amended) |
| R2-ENGINE-1237 | static analysis | ● active |
| R2-ENGINE-1238 | static analysis | ● active |
| R2-ENGINE-1239 | static analysis | ● active |
| R2-ENGINE-1240 | static analysis | ● active (amended) |
| R2-ENGINE-1241 | static analysis | ● active (amended) |
| R2-ENGINE-1242 | mixed | ● active (amended) |
| R2-ENGINE-1244 | static analysis | ● active (amended) |
| R2-ENGINE-1245 | static analysis | ● active (amended) |
| R2-ENGINE-1246 | static analysis | ● active (amended) |
| R2-ENGINE-1247 | static analysis | ● active |
| R2-ENGINE-1248 | static analysis | ● active (amended) |
| R2-ENGINE-1249 | static analysis | ● active |
| R2-ENGINE-1250 | static analysis | ● active |
| R2-ENGINE-1252 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1253 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-1254 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1255 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1256 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1260 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1261 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1262 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1263 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1268 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1269 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1270 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1271 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1272 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1273 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1274 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1710 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1711 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1712 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1288 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1289 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1290 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1291 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1292 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1293 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1300 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1301 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1302 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1303 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1304 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1305 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1306 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1307 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1308 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1635 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1636 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1637 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1638 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1639 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1640 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1641 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1642 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1643 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1644 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1645 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1324 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-1325 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1326 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1327 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1328 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-1338 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1339 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1340 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1341 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1342 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-1352 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1353 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1354 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1355 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1356 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1357 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1358 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1359 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1360 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1361 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1362 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1366 | static analysis | ● active (amended) |
| R2-ENGINE-1367 | static analysis | ● active (amended) |
| R2-ENGINE-1382 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1383 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1384 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1385 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1386 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1387 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1438 | static analysis | ● active |
| R2-ENGINE-1439 | static analysis | ● active |
| R2-ENGINE-1440 | static analysis | ● active (amended) |
| R2-ENGINE-1441 | static analysis | ● active |
| R2-ENGINE-1442 | static analysis | ● active |
| R2-ENGINE-1418 | static analysis | ● active (amended) |
| R2-ENGINE-1419 | static analysis | ● active (amended) |
| R2-ENGINE-1420 | static analysis | ● active (amended) |
| R2-ENGINE-1421 | static analysis | ● active (amended) |
| R2-ENGINE-1422 | static analysis | ● active |
| R2-ENGINE-1398 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1399 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1400 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1401 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1402 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1403 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1312 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1313 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1314 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1315 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1316 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1317 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1318 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1319 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-1450 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1451 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1452 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1453 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1490 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1491 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1492 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1493 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1494 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1495 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1496 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1497 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1498 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1499 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1515 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1516 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1517 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-1518 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1519 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1520 | mixed | ● active (branch candidate) |
| R2-ENGINE-1560 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1561 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1562 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1563 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1564 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1565 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1566 | mixed | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1567 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1568 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1569 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1590 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1591 | mixed | ● active (branch candidate, amended) |
| R2-ENGINE-1592 | mixed | ● active (branch candidate) |
| R2-ENGINE-1593 | mixed | ● active (branch candidate) |
| R2-ENGINE-1575 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1576 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1577 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1578 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1530 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1531 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1532 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1533 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1534 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1535 | mixed | ● active (branch candidate) |
| R2-ENGINE-1536 | mixed | ● active (branch candidate) |
| R2-ENGINE-1537 | mixed | ● active (branch candidate) |
| R2-ENGINE-1650 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1651 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1652 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1653 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1654 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-1545 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1546 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1547 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1548 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-1549 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1550 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1605 | static analysis | ● active (amended) |
| R2-ENGINE-1606 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1607 | static analysis | ● active (amended) |
| R2-ENGINE-1680 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1681 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1682 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1683 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1684 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1685 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1665 | static analysis | ● active |
| R2-ENGINE-1666 | static analysis | ● active |
| R2-ENGINE-1667 | static analysis | ● active (amended) |
| R2-ENGINE-1668 | static analysis | ● active |
| R2-ENGINE-1669 | static analysis | ● active |
| R2-ENGINE-1670 | static analysis | ● active (amended) |
| R2-ENGINE-1671 | static analysis | ● active |
| R2-ENGINE-1672 | static analysis | ● active |
| R2-ENGINE-1620 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1621 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1622 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1623 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1624 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1625 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1626 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1627 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1628 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1629 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1630 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1695 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1696 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1697 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1698 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1699 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1700 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-1701 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1740 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1741 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1742 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1743 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1744 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1745 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1746 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1747 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1748 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1749 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-1725 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1726 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1727 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1728 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1729 | mixed | ● active (branch candidate) |
| R2-ENGINE-1730 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1775 | static analysis | ● active (branch candidate) |
| R2-ENGINE-1776 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1777 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1778 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1779 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-1787 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1788 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1789 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1790 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1791 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1792 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1793 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1794 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1795 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1801 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1802 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1803 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1804 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1805 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1840 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1841 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1842 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1843 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1844 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1845 | static analysis | ✔ promoted (partially retracted, branch candidate, amended) |
| R2-ENGINE-1846 | static analysis | ✔ promoted (partially retracted, amended, branch candidate) |
| R2-ENGINE-1816 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1817 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1818 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1819 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1820 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1821 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-1852 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-1853 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1854 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2040 | static analysis | ✔ promoted |
| R2-ENGINE-2041 | static analysis | ✔ promoted |
| R2-ENGINE-2042 | static analysis | ✔ promoted |
| R2-ENGINE-2043 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-2060 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2061 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-2062 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2070 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2071 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2072 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2073 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2074 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2090 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-2091 | static analysis | ✔ promoted |
| R2-ENGINE-2092 | static analysis | ✔ promoted |
| R2-ENGINE-2093 | static analysis | ✔ promoted |
| R2-ENGINE-2094 | static analysis | ✔ promoted |
| R2-ENGINE-2095 | static analysis | ✔ promoted |
| R2-ENGINE-2096 | static analysis | ✔ promoted |
| R2-ENGINE-2097 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-2110 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2111 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2112 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2113 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2130 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2131 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2132 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2133 | mixed | ● active (branch candidate) |
| R2-ENGINE-2134 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2135 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2136 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2137 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2138 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2139 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2140 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2141 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2142 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2143 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2150 | mixed | ● active (branch candidate) |
| R2-ENGINE-2151 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2152 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2153 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2154 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2155 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2156 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2157 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2170 | static analysis | ● active (amended) |
| R2-ENGINE-2171 | static analysis | ● active |
| R2-ENGINE-2172 | static analysis | ● active |
| R2-ENGINE-2173 | static analysis | ● active |
| R2-ENGINE-2174 | static analysis | ● active |
| R2-ENGINE-2175 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2176 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2177 | static analysis | ● active (amended) |
| R2-ENGINE-2178 | static analysis | ● active |
| R2-ENGINE-1864 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1865 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1866 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1867 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1868 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-1876 | static analysis | ● active (amended) |
| R2-ENGINE-1877 | static analysis | ● active (amended) |
| R2-ENGINE-1878 | static analysis | ● active |
| R2-ENGINE-1879 | static analysis | ● active (amended) |
| R2-ENGINE-1880 | static analysis | ● active (amended) |
| R2-ENGINE-2455 | static analysis | ● active (amended) |
| R2-ENGINE-2456 | static analysis | ● active (amended) |
| R2-ENGINE-2457 | static analysis | ● active (amended) |
| R2-ENGINE-2458 | static analysis | ● active (amended) |
| R2-ENGINE-2459 | static analysis | ● active (amended) |
| R2-ENGINE-2460 | static analysis | ● active (amended) |
| R2-ENGINE-2461 | static analysis | ● active (amended) |
| R2-ENGINE-2462 | static analysis | ● active (amended) |
| R2-ENGINE-2435 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-2436 | static analysis | ● active (branch candidate) |
| R2-ENGINE-2437 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2438 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2439 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2480 | static analysis | ● active (amended) |
| R2-ENGINE-2481 | static analysis | ● active (amended) |
| R2-ENGINE-2482 | static analysis | ● active |
| R2-ENGINE-2483 | static analysis | ● active (amended) |
| R2-ENGINE-2484 | static analysis | ● active (amended) |
| R2-ENGINE-2485 | static analysis | ● active |
| R2-ENGINE-2500 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2501 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2502 | mixed | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-2503 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2504 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2505 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2506 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2507 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2508 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2509 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2530 | static analysis | ● active (amended) |
| R2-ENGINE-2531 | static analysis | ● active (amended) |
| R2-ENGINE-2532 | static analysis | ● active (amended) |
| R2-ENGINE-2533 | static analysis | ● active (amended) |
| R2-ENGINE-2534 | static analysis | ● active (amended) |
| R2-ENGINE-2535 | static analysis | ● active (amended) |
| R2-ENGINE-2536 | static analysis | ● active (amended) |
| R2-ENGINE-2590 | static analysis | ● active |
| R2-ENGINE-2591 | static analysis | ● active (amended) |
| R2-ENGINE-2592 | static analysis | ● active (amended) |
| R2-ENGINE-2593 | mixed | ● active |
| R2-ENGINE-2560 | static analysis | ● active |
| R2-ENGINE-2561 | static analysis | ● active |
| R2-ENGINE-2562 | static analysis | ● active (amended) |
| R2-ENGINE-2563 | static analysis | ● active (amended) |
| R2-ENGINE-2564 | static analysis | ● active (amended) |
| R2-ENGINE-2565 | static analysis | ● active (amended) |
| R2-ENGINE-2566 | static analysis | ● active |
| R2-ENGINE-2567 | static analysis | ● active (amended) |
| R2-ENGINE-2568 | static analysis | ● active (amended) |
| R2-ENGINE-2615 | static analysis | ● active |
| R2-ENGINE-2616 | static analysis | ● active |
| R2-ENGINE-2617 | static analysis | ● active (amended) |
| R2-ENGINE-2618 | static analysis | ● active |
| R2-ENGINE-2619 | static analysis | ● active (amended) |
| R2-ENGINE-2620 | static analysis | ● active (amended) |
| R2-ENGINE-2630 | static analysis | ● active (amended) |
| R2-ENGINE-2631 | static analysis | ● active (amended) |
| R2-ENGINE-2632 | static analysis | ● active (amended) |
| R2-ENGINE-2633 | static analysis | ● active |
| R2-ENGINE-2634 | static analysis | ● active (amended) |
| R2-ENGINE-2635 | static analysis | ● active (amended) |
| R2-ENGINE-2636 | static analysis | ● active (amended) |
| R2-ENGINE-2650 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2651 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-2652 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2653 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2654 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2655 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2656 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2657 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2658 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2750 | static analysis | ● active |
| R2-ENGINE-2751 | static analysis | ● active |
| R2-ENGINE-2752 | static analysis | ● active (amended) |
| R2-ENGINE-2753 | static analysis | ● active |
| R2-ENGINE-2754 | static analysis | ● active |
| R2-ENGINE-2755 | static analysis | ● active (amended) |
| R2-ENGINE-2756 | static analysis | ● active (amended) |
| R2-ENGINE-2757 | static analysis | ● active |
| R2-ENGINE-2758 | static analysis | ● active (amended) |
| R2-ENGINE-2759 | static analysis | ● active (amended) |
| R2-ENGINE-2760 | static analysis | ● active (amended) |
| R2-ENGINE-2761 | static analysis | ● active |
| R2-ENGINE-2690 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2691 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2692 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2693 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2694 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2695 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-2696 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2697 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-2790 | static analysis | ● active (amended) |
| R2-ENGINE-2791 | static analysis | ● active (amended) |
| R2-ENGINE-2792 | static analysis | ● active (amended) |
| R2-ENGINE-2793 | static analysis | ● active |
| R2-ENGINE-2794 | static analysis | ● active (amended) |
| R2-ENGINE-2795 | static analysis | ● active (amended) |
| R2-ENGINE-2796 | static analysis | ● active |
| R2-ENGINE-2797 | static analysis | ● active (amended) |
| R2-ENGINE-2798 | static analysis | ● active (amended) |
| R2-ENGINE-2799 | static analysis | ● active |
| R2-ENGINE-2800 | static analysis | ● active |
| R2-ENGINE-2801 | static analysis | ● active |
| R2-ENGINE-2802 | static analysis | ● active |
| R2-ENGINE-2803 | static analysis | ● active (amended) |
| R2-ENGINE-2804 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-2805 | static analysis | ● active (amended) |
| R2-ENGINE-2806 | static analysis | ● active (amended) |
| R2-ENGINE-2807 | static analysis | ● active (amended) |
| R2-ENGINE-2808 | static analysis | ● active |
| R2-ENGINE-2809 | static analysis | ● active (amended) |
| R2-ENGINE-2810 | static analysis | ● active |
| R2-ENGINE-2910 | static analysis | ● active (amended) |
| R2-ENGINE-2911 | static analysis | ● active (amended) |
| R2-ENGINE-2912 | static analysis | ● active |
| R2-ENGINE-2913 | static analysis | ● active (amended) |
| R2-ENGINE-2914 | static analysis | ● active |
| R2-ENGINE-2915 | static analysis | ● active (amended) |
| R2-ENGINE-2916 | static analysis | ● active |
| R2-ENGINE-2917 | static analysis | ● active (amended) |
| R2-ENGINE-2918 | static analysis | ● active |
| R2-ENGINE-2919 | static analysis | ● active (amended) |
| R2-ENGINE-2920 | static analysis | ● active (amended) |
| R2-ENGINE-2921 | static analysis | ● active |
| R2-ENGINE-2670 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2671 | static analysis | ● active (amended) |
| R2-ENGINE-2672 | static analysis | ● active (amended) |
| R2-ENGINE-2673 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2674 | static analysis | ● active |
| R2-ENGINE-2675 | static analysis | ● active (amended) |
| R2-ENGINE-2710 | static analysis | ● active |
| R2-ENGINE-2711 | static analysis | ● active |
| R2-ENGINE-2712 | static analysis | ● active |
| R2-ENGINE-2713 | static analysis | ● active |
| R2-ENGINE-2714 | static analysis | ● active |
| R2-ENGINE-2715 | static analysis | ● active |
| R2-ENGINE-2716 | static analysis | ● active (amended) |
| R2-ENGINE-2717 | static analysis | ● active |
| R2-ENGINE-2718 | static analysis | ● active |
| R2-ENGINE-2719 | static analysis | ● active (amended) |
| R2-ENGINE-2720 | static analysis | ● active |
| R2-ENGINE-2830 | static analysis | ● active (amended) |
| R2-ENGINE-2831 | static analysis | ● active |
| R2-ENGINE-2832 | static analysis | ● active (amended) |
| R2-ENGINE-2833 | static analysis | ● active (amended) |
| R2-ENGINE-2834 | static analysis | ● active (amended) |
| R2-ENGINE-2835 | static analysis | ● active |
| R2-ENGINE-2836 | static analysis | ● active |
| R2-ENGINE-2837 | static analysis | ● active |
| R2-ENGINE-2838 | static analysis | ● active |
| R2-ENGINE-2839 | static analysis | ● active |
| R2-ENGINE-2870 | static analysis | ● active |
| R2-ENGINE-2871 | static analysis | ● active |
| R2-ENGINE-2872 | static analysis | ● active |
| R2-ENGINE-2873 | static analysis | ● active |
| R2-ENGINE-2874 | static analysis | ● active (amended) |
| R2-ENGINE-2875 | static analysis | ● active |
| R2-ENGINE-2876 | static analysis | ● active |
| R2-ENGINE-2877 | static analysis | ● active |
| R2-ENGINE-2878 | static analysis | ● active |
| R2-ENGINE-2879 | static analysis | ● active (amended) |
| R2-ENGINE-2880 | static analysis | ● active (amended) |
| R2-ENGINE-2881 | static analysis | ● active (amended) |
| R2-ENGINE-2882 | static analysis | ● active (amended) |
| R2-ENGINE-3080 | static analysis | ● active (amended) |
| R2-ENGINE-3081 | static analysis | ● active (amended) |
| R2-ENGINE-3082 | static analysis | ● active |
| R2-ENGINE-3083 | static analysis | ● active (amended) |
| R2-ENGINE-3084 | static analysis | ● active (amended) |
| R2-ENGINE-3085 | static analysis | ● active (amended) |
| R2-ENGINE-3086 | static analysis | ● active (amended) |
| R2-ENGINE-3087 | static analysis | ● active (amended) |
| R2-ENGINE-3088 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-3089 | static analysis | ● active |
| R2-ENGINE-3090 | static analysis | ● active |
| R2-ENGINE-3091 | static analysis | ● active |
| R2-ENGINE-3092 | static analysis | ● active (amended) |
| R2-ENGINE-3093 | static analysis | ● active (amended) |
| R2-ENGINE-2950 | static analysis | ● active (amended) |
| R2-ENGINE-2951 | mixed | ● active |
| R2-ENGINE-2952 | static analysis | ● active |
| R2-ENGINE-2953 | static analysis | ● active |
| R2-ENGINE-2954 | static analysis | ● active (amended) |
| R2-ENGINE-2955 | static analysis | ● active |
| R2-ENGINE-2956 | static analysis | ● active |
| R2-ENGINE-2957 | static analysis | ● active |
| R2-ENGINE-2965 | static analysis | ● active |
| R2-ENGINE-2966 | static analysis | ● active (amended) |
| R2-ENGINE-2967 | static analysis | ● active |
| R2-ENGINE-2968 | mixed | ● active |
| R2-ENGINE-2969 | static analysis | ● active |
| R2-ENGINE-2970 | static analysis | ● active |
| R2-ENGINE-2971 | static analysis | ● active (amended) |
| R2-ENGINE-2972 | static analysis | ● active (amended) |
| R2-ENGINE-2973 | static analysis | ● active (amended) |
| R2-ENGINE-2974 | static analysis | ● active (amended) |
| R2-ENGINE-2975 | static analysis | ● active (amended) |
| R2-ENGINE-2976 | static analysis | ● active (amended) |
| R2-ENGINE-2977 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-2978 | static analysis | ● active (amended) |
| R2-ENGINE-2979 | static analysis | ● active (amended) |
| R2-ENGINE-2980 | static analysis | ● active (amended) |
| R2-ENGINE-2981 | static analysis | ● active (amended) |
| R2-ENGINE-3035 | static analysis | ● active (amended) |
| R2-ENGINE-3036 | static analysis | ● active (amended) |
| R2-ENGINE-3037 | static analysis | ● active (amended) |
| R2-ENGINE-3038 | static analysis | ● active (amended) |
| R2-ENGINE-3039 | static analysis | ● active (amended) |
| R2-ENGINE-3040 | static analysis | ● active (amended) |
| R2-ENGINE-3041 | static analysis | ● active |
| R2-ENGINE-3042 | static analysis | ● active (amended) |
| R2-ENGINE-3043 | static analysis | ● active (amended) |
| R2-ENGINE-3044 | static analysis | ● active (amended) |
| R2-ENGINE-3045 | static analysis | ● active |
| R2-ENGINE-3046 | static analysis | ● active (amended) |
| R2-ENGINE-3047 | static analysis | ● active (amended) |
| R2-ENGINE-3048 | static analysis | ● active |
| R2-ENGINE-3049 | static analysis | ● active |
| R2-ENGINE-3050 | static analysis | ● active (amended) |
| R2-ENGINE-3052 | static analysis | ● active (amended) |
| R2-ENGINE-3051 | static analysis | ● active (amended) |
| R2-ENGINE-3053 | static analysis | ● active (amended) |
| R2-ENGINE-3054 | static analysis | ● active (amended) |
| R2-ENGINE-3200 | static analysis | ● active (amended) |
| R2-ENGINE-3201 | static analysis | ● active |
| R2-ENGINE-3202 | static analysis | ● active (amended) |
| R2-ENGINE-3203 | static analysis | ● active (amended) |
| R2-ENGINE-3204 | static analysis | ● active (amended) |
| R2-ENGINE-3205 | static analysis | ● active (amended) |
| R2-ENGINE-3206 | static analysis | ● active |
| R2-ENGINE-3150 | static analysis | ● active (amended) |
| R2-ENGINE-3151 | static analysis | ● active |
| R2-ENGINE-3152 | static analysis | ● active |
| R2-ENGINE-3153 | static analysis | ● active |
| R2-ENGINE-3154 | static analysis | ● active (amended) |
| R2-ENGINE-3155 | static analysis | ● active (amended) |
| R2-ENGINE-3156 | static analysis | ● active |
| R2-ENGINE-3157 | static analysis | ● active |
| R2-ENGINE-3158 | mixed | ● active |
| R2-ENGINE-3159 | static analysis | ● active |
| R2-ENGINE-2995 | static analysis | ● active (amended) |
| R2-ENGINE-2996 | static analysis | ● active (amended) |
| R2-ENGINE-2997 | static analysis | ● active |
| R2-ENGINE-2998 | static analysis | ● active (amended) |
| R2-ENGINE-2999 | static analysis | ● active (amended) |
| R2-ENGINE-3000 | static analysis | ● active (amended) |
| R2-ENGINE-3001 | static analysis | ● active (amended) |
| R2-ENGINE-3002 | static analysis | ● active (amended) |
| R2-ENGINE-3003 | static analysis | ● active (amended) |
| R2-ENGINE-3004 | static analysis | ● active (amended) |
| R2-ENGINE-3005 | static analysis | ● active (amended) |
| R2-ENGINE-3006 | static analysis | ● active (amended) |
| R2-ENGINE-3007 | static analysis | ● active (amended) |
| R2-ENGINE-3008 | static analysis | ● active (amended) |
| R2-ENGINE-3009 | static analysis | ● active (amended) |
| R2-ENGINE-3010 | static analysis | ● active (amended) |
| R2-ENGINE-3011 | static analysis | ● active (amended) |
| R2-ENGINE-3012 | static analysis | ● active |
| R2-ENGINE-3013 | static analysis | ● active |
| R2-ENGINE-3014 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-3320 | static analysis | ● active (amended) |
| R2-ENGINE-3321 | static analysis | ● active (amended) |
| R2-ENGINE-3322 | static analysis | ● active (amended) |
| R2-ENGINE-3323 | static analysis | ● active |
| R2-ENGINE-3324 | static analysis | ● active |
| R2-ENGINE-3325 | static analysis | ● active (amended) |
| R2-ENGINE-3326 | static analysis | ● active (amended) |
| R2-ENGINE-3240 | static analysis | ● active (amended) |
| R2-ENGINE-3241 | static analysis | ● active (amended) |
| R2-ENGINE-3242 | static analysis | ● active |
| R2-ENGINE-3243 | static analysis | ● active |
| R2-ENGINE-3244 | static analysis | ● active |
| R2-ENGINE-3245 | static analysis | ● active (amended) |
| R2-ENGINE-3246 | static analysis | ● active |
| R2-ENGINE-3247 | static analysis | ● active (amended) |
| R2-ENGINE-3270 | static analysis | ● active |
| R2-ENGINE-3271 | static analysis | ● active |
| R2-ENGINE-3272 | static analysis | ● active |
| R2-ENGINE-3273 | static analysis | ● active |
| R2-ENGINE-3274 | static analysis | ● active (amended) |
| R2-ENGINE-3275 | static analysis | ● active (amended) |
| R2-ENGINE-3276 | static analysis | ● active (amended) |
| R2-ENGINE-3277 | static analysis | ● active (amended) |
| R2-ENGINE-3278 | static analysis | ● active (amended) |
| R2-ENGINE-3279 | static analysis | ● active (amended) |
| R2-ENGINE-3280 | static analysis | ● active (amended) |
| R2-ENGINE-3281 | static analysis | ● active (amended) |
| R2-ENGINE-3370 | static analysis | ● active (amended) |
| R2-ENGINE-3371 | mixed | ● active |
| R2-ENGINE-3372 | static analysis | ● active |
| R2-ENGINE-3373 | static analysis | ● active |
| R2-ENGINE-3374 | static analysis | ● active (amended) |
| R2-ENGINE-3375 | static analysis | ● active |
| R2-ENGINE-3376 | static analysis | ● active |
| R2-ENGINE-3377 | static analysis | ● active |
| R2-ENGINE-3378 | static analysis | ● active |
| R2-ENGINE-3379 | static analysis | ● active |
| R2-ENGINE-3490 | static analysis | ● active |
| R2-ENGINE-3491 | static analysis | ● active |
| R2-ENGINE-3492 | static analysis | ● active |
| R2-ENGINE-3493 | static analysis | ● active (amended) |
| R2-ENGINE-3494 | static analysis | ● active (amended) |
| R2-ENGINE-3470 | static analysis | ● active |
| R2-ENGINE-3471 | static analysis | ● active |
| R2-ENGINE-3472 | static analysis | ● active |
| R2-ENGINE-3473 | static analysis | ● active |
| R2-ENGINE-3474 | static analysis | ● active |
| R2-ENGINE-3475 | static analysis | ● active (amended) |
| R2-ENGINE-3476 | static analysis | ● active |
| R2-ENGINE-3477 | static analysis | ● active |
| R2-ENGINE-3478 | static analysis | ● active |
| R2-ENGINE-3479 | static analysis | ● active |
| R2-ENGINE-3480 | static analysis | ● active |
| R2-ENGINE-3100 | static analysis | ● active |
| R2-ENGINE-3101 | static analysis | ● active |
| R2-ENGINE-3102 | static analysis | ● active (amended) |
| R2-ENGINE-3103 | static analysis | ● active |
| R2-ENGINE-3104 | static analysis | ● active (amended) |
| R2-ENGINE-3105 | static analysis | ● active |
| R2-ENGINE-3106 | static analysis | ● active (amended) |
| R2-ENGINE-3107 | static analysis | ● active (amended) |
| R2-ENGINE-3108 | static analysis | ● active (amended) |
| R2-ENGINE-3109 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-3110 | static analysis | ● active (amended) |
| R2-ENGINE-3111 | static analysis | ● active (amended) |
| R2-ENGINE-3112 | static analysis | ● active (amended) |
| R2-ENGINE-3113 | static analysis | ● active |
| R2-ENGINE-3114 | static analysis | ● active (amended) |
| R2-ENGINE-3115 | static analysis | ● active |
| R2-ENGINE-3116 | static analysis | ● active (amended) |
| R2-ENGINE-3117 | static analysis | ● active (amended) |
| R2-ENGINE-3118 | static analysis | ● active (amended) |
| R2-ENGINE-3530 | static analysis | ● active (amended) |
| R2-ENGINE-3531 | static analysis | ● active (amended) |
| R2-ENGINE-3532 | static analysis | ● active |
| R2-ENGINE-3533 | static analysis | ● active |
| R2-ENGINE-3534 | static analysis | ● active |
| R2-ENGINE-3535 | static analysis | ● active |
| R2-ENGINE-3420 | static analysis | ● active (amended) |
| R2-ENGINE-3421 | static analysis | ● active |
| R2-ENGINE-3422 | static analysis | ● active |
| R2-ENGINE-3423 | mixed | ● active |
| R2-ENGINE-3424 | static analysis | ● active (amended) |
| R2-ENGINE-3425 | static analysis | ● active |
| R2-ENGINE-3426 | static analysis | ● active |
| R2-ENGINE-3427 | static analysis | ● active |
| R2-ENGINE-3428 | static analysis | ● active |
| R2-ENGINE-3429 | static analysis | ● active (amended) |
| R2-ENGINE-3430 | static analysis | ● active |
| R2-ENGINE-3431 | static analysis | ● active |
| R2-ENGINE-3432 | mixed | ● active |
| R2-ENGINE-3550 | static analysis | ● active |
| R2-ENGINE-3551 | static analysis | ● active |
| R2-ENGINE-3552 | static analysis | ● active |
| R2-ENGINE-3565 | static analysis | ● active |
| R2-ENGINE-3566 | static analysis | ● active |
| R2-ENGINE-3567 | static analysis | ● active |
| R2-ENGINE-3568 | static analysis | ● active |
| R2-ENGINE-3569 | static analysis | ● active (amended) |
| R2-ENGINE-3570 | static analysis | ● active |
| R2-ENGINE-3571 | static analysis | ● active (amended) |
| R2-ENGINE-3572 | static analysis | ● active |
| R2-ENGINE-3573 | static analysis | ● active |
| R2-ENGINE-3574 | static analysis | ● active |
| R2-ENGINE-3765 | static analysis | ● active |
| R2-ENGINE-3766 | static analysis | ● active |
| R2-ENGINE-3767 | static analysis | ● active |
| R2-ENGINE-3768 | static analysis | ● active (amended) |
| R2-ENGINE-3769 | static analysis | ● active |
| R2-ENGINE-3645 | static analysis | ● active |
| R2-ENGINE-3646 | static analysis | ● active |
| R2-ENGINE-3647 | static analysis | ● active |
| R2-ENGINE-3648 | static analysis | ● active |
| R2-ENGINE-3649 | static analysis | ● active (amended) |
| R2-ENGINE-3650 | static analysis | ● active |
| R2-ENGINE-3745 | static analysis | ● active |
| R2-ENGINE-3746 | static analysis | ● active |
| R2-ENGINE-3747 | static analysis | ● active |
| R2-ENGINE-3748 | static analysis | ● active |
| R2-ENGINE-3749 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-3750 | static analysis | ● active (amended) |
| R2-ENGINE-3751 | static analysis | ● active (amended) |
| R2-ENGINE-3752 | static analysis | ● active (amended) |
| R2-ENGINE-3585 | static analysis | ● active (amended) |
| R2-ENGINE-3586 | static analysis | ● active |
| R2-ENGINE-3587 | static analysis | ● active (amended) |
| R2-ENGINE-3588 | static analysis | ● active |
| R2-ENGINE-3605 | static analysis | ● active (amended) |
| R2-ENGINE-3606 | static analysis | ● active (amended) |
| R2-ENGINE-3607 | static analysis | ● active |
| R2-ENGINE-3608 | static analysis | ● active |
| R2-ENGINE-3609 | static analysis | ● active |
| R2-ENGINE-3610 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-3611 | static analysis | ● active |
| R2-ENGINE-3705 | static analysis | ● active |
| R2-ENGINE-3706 | static analysis | ● active |
| R2-ENGINE-3707 | static analysis | ● active |
| R2-ENGINE-3708 | static analysis | ● active (amended) |
| R2-ENGINE-3709 | static analysis | ● active |
| R2-ENGINE-3710 | static analysis | ● active |
| R2-ENGINE-3711 | static analysis | ● active |
| R2-ENGINE-3712 | static analysis | ● active |
| R2-ENGINE-3713 | static analysis | ● active |
| R2-ENGINE-3714 | static analysis | ● active (amended) |
| R2-ENGINE-3725 | static analysis | ● active (amended) |
| R2-ENGINE-3726 | static analysis | ● active |
| R2-ENGINE-3727 | static analysis | ● active (amended) |
| R2-ENGINE-3728 | static analysis | ● active |
| R2-ENGINE-3729 | static analysis | ● active (amended) |
| R2-ENGINE-3730 | static analysis | ● active (partially retracted, amended) |
| R2-ENGINE-3731 | static analysis | ● active (amended) |
| R2-ENGINE-3732 | static analysis | ● active |
| R2-ENGINE-3733 | static analysis | ● active |
| R2-ENGINE-3734 | static analysis | ● active |
| R2-ENGINE-3685 | static analysis | ● active |
| R2-ENGINE-3686 | static analysis | ● active |
| R2-ENGINE-3687 | static analysis | ● active |
| R2-ENGINE-3688 | static analysis | ● active |
| R2-ENGINE-3689 | static analysis | ● active |
| R2-ENGINE-3690 | static analysis | ● active |
| R2-ENGINE-3691 | static analysis | ● active (amended) |
| R2-ENGINE-3692 | static analysis | ● active |
| R2-ENGINE-3693 | static analysis | ● active (amended) |
| R2-ENGINE-3810 | static analysis | ● active |
| R2-ENGINE-3811 | static analysis | ● active |
| R2-ENGINE-3812 | static analysis | ● active |
| R2-ENGINE-3813 | static analysis | ● active |
| R2-ENGINE-3814 | static analysis | ● active (amended) |
| R2-ENGINE-3815 | static analysis | ● active |
| R2-ENGINE-3816 | static analysis | ● active |
| R2-ENGINE-3817 | static analysis | ● active |
| R2-ENGINE-3818 | static analysis | ● active |
| R2-ENGINE-3819 | static analysis | ● active (amended) |
| R2-ENGINE-3820 | static analysis | ● active |
| R2-ENGINE-3785 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-3786 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-3787 | static analysis | ✔ promoted |
| R2-ENGINE-3788 | static analysis | ✔ promoted |
| R2-ENGINE-3830 | static analysis | ● active |
| R2-ENGINE-3831 | static analysis | ● active |
| R2-ENGINE-3832 | static analysis | ● active |
| R2-ENGINE-3833 | mixed | ● active (amended) |
| R2-ENGINE-3834 | static analysis | ● active (amended) |
| R2-ENGINE-3835 | static analysis | ● active |
| R2-ENGINE-3836 | static analysis | ● active |
| R2-ENGINE-3837 | static analysis | ● active |
| R2-ENGINE-3838 | static analysis | ● active |
| R2-ENGINE-3850 | static analysis | ● active (amended) |
| R2-ENGINE-3851 | static analysis | ● active (amended) |
| R2-ENGINE-3852 | static analysis | ● active (amended) |
| R2-ENGINE-3853 | static analysis | ● active |
| R2-ENGINE-3854 | static analysis | ● active (amended) |
| R2-ENGINE-3855 | static analysis | ● active (amended) |
| R2-ENGINE-3856 | static analysis | ● active (amended) |
| R2-ENGINE-3890 | static analysis | ● active (amended) |
| R2-ENGINE-3891 | static analysis | ● active |
| R2-ENGINE-3892 | static analysis | ● active |
| R2-ENGINE-3900 | static analysis | ● active (amended) |
| R2-ENGINE-3901 | static analysis | ● active |
| R2-ENGINE-3902 | static analysis | ● active |
| R2-ENGINE-3903 | static analysis | ● active |
| R2-ENGINE-3904 | static analysis | ● active |
| R2-ENGINE-3950 | static analysis | ● active |
| R2-ENGINE-3951 | static analysis | ● active |
| R2-ENGINE-3952 | static analysis | ● active |
| R2-ENGINE-3953 | static analysis | ● active |
| R2-ENGINE-3954 | static analysis | ● active (amended) |
| R2-ENGINE-3955 | static analysis | ● active (amended) |
| R2-ENGINE-3990 | static analysis | ● active |
| R2-ENGINE-3991 | static analysis | ● active |
| R2-ENGINE-3992 | mixed | ● active |
| R2-ENGINE-3993 | static analysis | ● active |
| R2-ENGINE-3994 | static analysis | ● active |
| R2-ENGINE-3995 | mixed | ● active (amended) |
| R2-ENGINE-3930 | static analysis | ● active (amended) |
| R2-ENGINE-3931 | static analysis | ● active (amended) |
| R2-ENGINE-3932 | static analysis | ● active (amended) |
| R2-ENGINE-3933 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-3934 | static analysis | ● active |
| R2-ENGINE-4020 | static analysis | ● active (amended) |
| R2-ENGINE-4021 | static analysis | ● active (amended) |
| R2-ENGINE-4022 | static analysis | ● active |
| R2-ENGINE-4023 | static analysis | ● active |
| R2-ENGINE-4024 | static analysis | ● active (amended) |
| R2-ENGINE-4025 | static analysis | ● active |
| R2-ENGINE-4026 | static analysis | ● active |
| R2-ENGINE-3970 | static analysis | ● active (amended) |
| R2-ENGINE-3971 | static analysis | ● active |
| R2-ENGINE-3972 | static analysis | ● active |
| R2-ENGINE-3973 | static analysis | ● active |
| R2-ENGINE-4040 | static analysis | ● active |
| R2-ENGINE-4041 | static analysis | ● active |
| R2-ENGINE-4042 | static analysis | ● active |
| R2-ENGINE-4043 | static analysis | ● active (amended) |
| R2-ENGINE-4044 | static analysis | ● active |
| R2-ENGINE-4045 | static analysis | ● active |
| R2-ENGINE-4046 | static analysis | ● active |
| R2-ENGINE-4047 | static analysis | ● active |
| R2-ENGINE-4060 | static analysis | ● active (amended) |
| R2-ENGINE-4061 | static analysis | ● active |
| R2-ENGINE-4062 | static analysis | ● active |
| R2-ENGINE-4063 | static analysis | ● active |
| R2-ENGINE-4064 | static analysis | ● active |
| R2-ENGINE-4065 | static analysis | ● active |
| R2-ENGINE-4080 | static analysis | ● active |
| R2-ENGINE-4081 | static analysis | ● active |
| R2-ENGINE-4082 | static analysis | ● active (amended) |
| R2-ENGINE-4083 | static analysis | ● active |
| R2-ENGINE-4084 | static analysis | ● active |
| R2-ENGINE-4085 | static analysis | ● active |
| R2-ENGINE-4086 | static analysis | ● active (amended) |
| R2-ENGINE-4087 | static analysis | ● active (amended) |
| R2-ENGINE-4088 | static analysis | ● active |
| R2-ENGINE-4089 | static analysis | ● active |
| R2-ENGINE-4090 | static analysis | ● active |
| R2-ENGINE-4091 | static analysis | ● active |
| R2-ENGINE-4100 | static analysis | ● active |
| R2-ENGINE-4101 | static analysis | ● active |
| R2-ENGINE-4102 | static analysis | ● active |
| R2-ENGINE-4103 | static analysis | ● active (amended) |
| R2-ENGINE-4104 | static analysis | ● active |
| R2-ENGINE-4105 | static analysis | ● active (amended) |
| R2-ENGINE-4120 | static analysis | ● active (amended) |
| R2-ENGINE-4121 | static analysis | ● active |
| R2-ENGINE-4340 | static analysis | ● active |
| R2-ENGINE-4341 | static analysis | ● active (amended) |
| R2-ENGINE-4342 | static analysis | ● active (amended) |
| R2-ENGINE-4343 | static analysis | ● active (amended) |
| R2-ENGINE-4344 | static analysis | ● active (amended) |
| R2-ENGINE-4345 | static analysis | ● active |
| R2-ENGINE-4346 | static analysis | ● active |
| R2-ENGINE-4347 | static analysis | ● active (amended) |
| R2-ENGINE-4175 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4176 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4177 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4178 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4179 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4180 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4181 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4182 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4183 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4150 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4151 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4152 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4153 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4154 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4155 | mixed | ● active (branch candidate) |
| R2-ENGINE-4156 | mixed | ● active (branch candidate) |
| R2-ENGINE-4315 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4316 | static analysis | ● active (amended) |
| R2-ENGINE-4317 | static analysis | ● active (amended) |
| R2-ENGINE-4318 | static analysis | ● active |
| R2-ENGINE-4319 | static analysis | ● active |
| R2-ENGINE-4320 | static analysis | ● active |
| R2-ENGINE-4321 | static analysis | ● active |
| R2-ENGINE-4200 | static analysis | ● active |
| R2-ENGINE-4201 | static analysis | ● active (amended) |
| R2-ENGINE-4202 | static analysis | ● active |
| R2-ENGINE-4130 | static analysis | ● active |
| R2-ENGINE-4131 | static analysis | ● active |
| R2-ENGINE-4132 | static analysis | ● active |
| R2-ENGINE-4133 | static analysis | ● active |
| R2-ENGINE-4134 | static analysis | ● active |
| R2-ENGINE-4135 | static analysis | ● active (amended) |
| R2-ENGINE-4136 | static analysis | ● active |
| R2-ENGINE-4137 | static analysis | ● active |
| R2-ENGINE-4138 | static analysis | ● active (amended) |
| R2-ENGINE-4139 | static analysis | ● active |
| R2-ENGINE-4415 | static analysis | ● active |
| R2-ENGINE-4416 | static analysis | ● active |
| R2-ENGINE-4417 | static analysis | ● active |
| R2-ENGINE-4418 | static analysis | ● active |
| R2-ENGINE-4419 | static analysis | ● active |
| R2-ENGINE-4420 | static analysis | ● active |
| R2-ENGINE-4421 | static analysis | ● active |
| R2-ENGINE-4422 | static analysis | ● active |
| R2-ENGINE-4423 | static analysis | ● active (amended) |
| R2-ENGINE-4424 | static analysis | ● active |
| R2-ENGINE-4425 | static analysis | ● active |
| R2-ENGINE-4426 | static analysis | ● active |
| R2-ENGINE-4390 | static analysis | ● active |
| R2-ENGINE-4391 | static analysis | ● active |
| R2-ENGINE-4392 | static analysis | ● active (amended) |
| R2-ENGINE-4393 | static analysis | ● active |
| R2-ENGINE-4394 | static analysis | ● active |
| R2-ENGINE-4395 | static analysis | ● active |
| R2-ENGINE-4396 | static analysis | ● active (amended) |
| R2-ENGINE-4397 | static analysis | ● active (amended) |
| R2-ENGINE-4398 | static analysis | ● active (amended) |
| R2-ENGINE-4399 | static analysis | ● active |
| R2-ENGINE-4400 | static analysis | ● active |
| R2-ENGINE-4401 | static analysis | ● active |
| R2-ENGINE-4290 | static analysis | ● active (amended) |
| R2-ENGINE-4291 | static analysis | ● active |
| R2-ENGINE-4292 | static analysis | ● active |
| R2-ENGINE-4293 | static analysis | ● active (amended) |
| R2-ENGINE-4294 | static analysis | ● active |
| R2-ENGINE-4295 | static analysis | ● active |
| R2-ENGINE-4296 | static analysis | ● active |
| R2-ENGINE-4297 | static analysis | ● active (amended) |
| R2-ENGINE-4298 | static analysis | ● active |
| R2-ENGINE-4299 | static analysis | ● active |
| R2-ENGINE-4365 | static analysis | ● active |
| R2-ENGINE-4366 | static analysis | ● active |
| R2-ENGINE-4260 | static analysis | ● active |
| R2-ENGINE-4261 | static analysis | ● active (amended) |
| R2-ENGINE-4262 | static analysis | ● active |
| R2-ENGINE-4263 | static analysis | ● active (amended) |
| R2-ENGINE-4264 | static analysis | ● active (amended) |
| R2-ENGINE-4265 | static analysis | ● active |
| R2-ENGINE-4266 | static analysis | ● active (amended) |
| R2-ENGINE-4267 | static analysis | ● active |
| R2-ENGINE-4268 | static analysis | ● active |
| R2-ENGINE-4269 | static analysis | ● active |
| R2-ENGINE-4270 | static analysis | ● active |
| R2-ENGINE-4440 | static analysis | ● active (amended) |
| R2-ENGINE-4441 | static analysis | ● active (amended) |
| R2-ENGINE-4442 | static analysis | ● active |
| R2-ENGINE-4443 | static analysis | ● active |
| R2-ENGINE-4444 | static analysis | ● active |
| R2-ENGINE-4445 | static analysis | ● active |
| R2-ENGINE-4446 | static analysis | ● active (amended) |
| R2-ENGINE-4447 | static analysis | ● active (amended) |
| R2-ENGINE-4448 | static analysis | ● active (amended) |
| R2-ENGINE-4449 | static analysis | ● active |
| R2-ENGINE-4465 | static analysis | ● active (amended) |
| R2-ENGINE-4466 | static analysis | ● active |
| R2-ENGINE-4467 | static analysis | ● active |
| R2-ENGINE-4468 | static analysis | ● active (amended) |
| R2-ENGINE-4469 | static analysis | ● active (amended) |
| R2-ENGINE-4470 | static analysis | ● active |
| R2-ENGINE-4471 | static analysis | ● active (amended) |
| R2-ENGINE-4620 | static analysis | ● active |
| R2-ENGINE-4621 | static analysis | ● active |
| R2-ENGINE-4622 | static analysis | ● active |
| R2-ENGINE-4640 | static analysis | ● active |
| R2-ENGINE-4641 | static analysis | ● active |
| R2-ENGINE-4642 | static analysis | ● active |
| R2-ENGINE-4643 | static analysis | ● active (amended) |
| R2-ENGINE-4485 | static analysis | ● active |
| R2-ENGINE-4486 | static analysis | ● active |
| R2-ENGINE-4487 | static analysis | ● active |
| R2-ENGINE-4488 | static analysis | ● active |
| R2-ENGINE-4489 | static analysis | ● active (amended) |
| R2-ENGINE-4490 | static analysis | ● active (amended) |
| R2-ENGINE-4491 | static analysis | ● active (amended) |
| R2-ENGINE-4492 | static analysis | ● active |
| R2-ENGINE-4493 | static analysis | ● active |
| R2-ENGINE-4494 | static analysis | ● active |
| R2-ENGINE-4500 | static analysis | ● active (amended) |
| R2-ENGINE-4501 | static analysis | ● active |
| R2-ENGINE-4502 | static analysis | ● active |
| R2-ENGINE-4503 | static analysis | ● active |
| R2-ENGINE-4504 | static analysis | ● active |
| R2-ENGINE-4230 | static analysis | ● active |
| R2-ENGINE-4231 | static analysis | ● active |
| R2-ENGINE-4232 | static analysis | ● active |
| R2-ENGINE-4233 | static analysis | ● active |
| R2-ENGINE-4234 | static analysis | ● active |
| R2-ENGINE-4235 | static analysis | ● active (amended) |
| R2-ENGINE-4236 | static analysis | ● active (amended) |
| R2-ENGINE-4237 | static analysis | ● active |
| R2-ENGINE-4238 | static analysis | ● active |
| R2-ENGINE-4510 | static analysis | ● active (amended) |
| R2-ENGINE-4511 | static analysis | ● active (amended) |
| R2-ENGINE-4512 | static analysis | ● active (amended) |
| R2-ENGINE-4513 | static analysis | ● active |
| R2-ENGINE-4514 | static analysis | ● active (amended) |
| R2-ENGINE-4515 | static analysis | ● active (amended) |
| R2-ENGINE-4520 | static analysis | ● active (amended) |
| R2-ENGINE-4521 | static analysis | ● active (amended) |
| R2-ENGINE-4522 | static analysis | ● active (amended) |
| R2-ENGINE-4523 | static analysis | ● active (amended) |
| R2-ENGINE-4530 | static analysis | ● active |
| R2-ENGINE-4531 | static analysis | ● active |
| R2-ENGINE-4532 | static analysis | ● active |
| R2-ENGINE-4533 | static analysis | ● active (amended) |
| R2-ENGINE-4534 | static analysis | ● active (amended) |
| R2-ENGINE-4540 | static analysis | ● active |
| R2-ENGINE-4541 | static analysis | ● active (amended) |
| R2-ENGINE-4542 | static analysis | ● active (amended) |
| R2-ENGINE-4543 | static analysis | ● active (amended) |
| R2-ENGINE-4544 | static analysis | ● active |
| R2-ENGINE-4545 | static analysis | ● active (amended) |
| R2-ENGINE-4546 | static analysis | ● active |
| R2-ENGINE-4600 | static analysis | ● active (amended) |
| R2-ENGINE-4601 | static analysis | ● active |
| R2-ENGINE-4602 | static analysis | ● active |
| R2-ENGINE-4560 | static analysis | ● active |
| R2-ENGINE-4561 | static analysis | ● active (amended) |
| R2-ENGINE-4562 | static analysis | ● active |
| R2-ENGINE-4563 | static analysis | ● active |
| R2-ENGINE-4564 | static analysis | ● active |
| R2-ENGINE-4565 | static analysis | ● active (amended) |
| R2-ENGINE-4566 | static analysis | ● active (amended) |
| R2-ENGINE-4567 | mixed | ● active |
| R2-ENGINE-4568 | static analysis | ● active |
| R2-ENGINE-4569 | static analysis | ● active |
| R2-ENGINE-4570 | mixed | ● active |
| R2-ENGINE-4571 | static analysis | ● active (amended) |
| R2-ENGINE-4572 | static analysis | ● active |
| R2-ENGINE-4573 | static analysis | ● active |
| R2-ENGINE-4670 | static analysis | ● active (amended) |
| R2-ENGINE-4671 | static analysis | ● active (amended) |
| R2-ENGINE-4672 | static analysis | ● active |
| R2-ENGINE-4673 | static analysis | ● active |
| R2-ENGINE-4674 | static analysis | ● active |
| R2-ENGINE-4675 | static analysis | ● active (amended) |
| R2-ENGINE-4760 | static analysis | ● active (amended) |
| R2-ENGINE-4761 | static analysis | ● active |
| R2-ENGINE-4762 | static analysis | ● active |
| R2-ENGINE-4763 | static analysis | ● active |
| R2-ENGINE-4764 | static analysis | ● active |
| R2-ENGINE-4765 | static analysis | ● active |
| R2-ENGINE-4580 | static analysis | ● active |
| R2-ENGINE-4581 | static analysis | ● active (amended) |
| R2-ENGINE-4582 | static analysis | ● active (amended) |
| R2-ENGINE-4583 | static analysis | ● active (amended) |
| R2-ENGINE-4584 | static analysis | ● active |
| R2-ENGINE-4585 | static analysis | ● active |
| R2-ENGINE-4586 | static analysis | ● active (amended) |
| R2-ENGINE-4587 | static analysis | ● active |
| R2-ENGINE-4730 | static analysis | ● active |
| R2-ENGINE-4731 | static analysis | ● active (amended) |
| R2-ENGINE-4732 | static analysis | ● active |
| R2-ENGINE-4733 | static analysis | ● active |
| R2-ENGINE-4734 | static analysis | ● active |
| R2-ENGINE-4735 | static analysis | ● active |
| R2-ENGINE-4736 | static analysis | ● active |
| R2-ENGINE-4700 | static analysis | ● active |
| R2-ENGINE-4701 | static analysis | ● active |
| R2-ENGINE-4702 | static analysis | ● active |
| R2-ENGINE-4703 | static analysis | ● active |
| R2-ENGINE-4704 | static analysis | ● active |
| R2-ENGINE-4705 | static analysis | ● active |
| R2-ENGINE-4706 | static analysis | ● active (amended, partially retracted) |
| R2-ENGINE-4707 | static analysis | ● active (amended) |
| R2-ENGINE-4708 | static analysis | ● active |
| R2-ENGINE-4830 | static analysis | ● active |
| R2-ENGINE-4850 | static analysis | ● active |
| R2-ENGINE-4851 | static analysis | ● active |
| R2-ENGINE-4852 | static analysis | ● active (amended) |
| R2-ENGINE-4853 | static analysis | ● active (amended) |
| R2-ENGINE-4854 | static analysis | ● active |
| R2-ENGINE-4855 | static analysis | ● active |
| R2-ENGINE-4856 | static analysis | ● active |
| R2-ENGINE-4857 | static analysis | ● active |
| R2-ENGINE-4858 | static analysis | ● active (amended) |
| R2-ENGINE-4859 | static analysis | ● active |
| R2-ENGINE-4860 | static analysis | ● active (amended) |
| R2-ENGINE-4861 | static analysis | ● active |
| R2-ENGINE-4862 | static analysis | ● active |
| R2-ENGINE-4863 | static analysis | ● active |
| R2-ENGINE-4864 | static analysis | ● active (amended) |
| R2-ENGINE-4865 | static analysis | ● active |
| R2-ENGINE-4890 | static analysis | ● active (amended) |
| R2-ENGINE-4891 | static analysis | ● active |
| R2-ENGINE-4892 | static analysis | ● active (amended) |
| R2-ENGINE-4893 | static analysis | ● active |
| R2-ENGINE-4870 | static analysis | ● active (amended) |
| R2-ENGINE-4871 | static analysis | ● active |
| R2-ENGINE-4872 | static analysis | ● active (amended) |
| R2-ENGINE-4873 | static analysis | ● active (amended) |
| R2-ENGINE-4874 | static analysis | ● active |
| R2-ENGINE-4875 | static analysis | ● active |
| R2-ENGINE-4876 | static analysis | ● active |
| R2-ENGINE-4877 | static analysis | ● active |
| R2-ENGINE-4878 | static analysis | ● active (amended) |
| R2-ENGINE-4879 | mixed | ● active (amended) |
| R2-ENGINE-4880 | static analysis | ● active |
| R2-ENGINE-4881 | static analysis | ● active |
| R2-ENGINE-4882 | static analysis | ● active (amended) |
| R2-ENGINE-4883 | static analysis | ● active |
| R2-ENGINE-4884 | static analysis | ● active (amended) |
| R2-ENGINE-4910 | static analysis | ✔ promoted |
| R2-ENGINE-4911 | static analysis | ✔ promoted |
| R2-ENGINE-4912 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-4913 | static analysis | ✔ promoted |
| R2-ENGINE-4914 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-4930 | static analysis | ● active |
| R2-ENGINE-5070 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5071 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5072 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5073 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5074 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5075 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5076 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5077 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5078 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5079 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5080 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5081 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5082 | static analysis | ✔ promoted (branch candidate, partially retracted, amended) |
| R2-ENGINE-5040 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5041 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5042 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5043 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5044 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5045 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5046 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5047 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5048 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5049 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5050 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5051 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4950 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4951 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4952 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-4953 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4954 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4955 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4956 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4957 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4958 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4959 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4960 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4961 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5010 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5011 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-5012 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5013 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5014 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5015 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5016 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-5017 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5018 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5019 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-5020 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-5021 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5022 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5400 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5401 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5402 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5403 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5404 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5405 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5406 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5407 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5408 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5409 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5160 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5161 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5162 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5163 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5164 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5165 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5166 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5167 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5168 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5169 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5170 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5171 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5172 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5190 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5191 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5192 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5193 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5194 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5195 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5196 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5197 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5198 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5199 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-4980 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4981 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4982 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4983 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4984 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4985 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4986 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4987 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4988 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4989 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4990 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-4991 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5130 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5131 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5132 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5133 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5134 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5135 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5136 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5137 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5138 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5139 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5140 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5141 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5100 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5101 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5102 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5103 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5104 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5105 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5106 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5107 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5108 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5109 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5110 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5111 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5250 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5251 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5252 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5253 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5254 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5255 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5256 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5257 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5258 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5259 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5260 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5261 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5310 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5311 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5312 | mixed | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5313 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5314 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5315 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5316 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5317 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5318 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5319 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5320 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5321 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5370 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5371 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5372 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5373 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5374 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5375 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5376 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-5377 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5378 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5379 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-ENGINE-5220 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5221 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5222 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5223 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5224 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5225 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5226 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5227 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5228 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5229 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5230 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5231 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5340 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5341 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5342 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5343 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5344 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5345 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5346 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5347 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5348 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5349 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5350 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5351 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5430 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5431 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5432 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5433 | mixed | ● active (branch candidate) |
| R2-ENGINE-5434 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5435 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5436 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5437 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5438 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5439 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5440 | static analysis | ● active (branch candidate) |
| R2-ENGINE-4940 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-4941 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4942 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-4943 | mixed | ✔ promoted (branch candidate) |
| R2-ENGINE-5520 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5521 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5522 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5523 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5524 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5525 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5526 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5527 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-5480 | static analysis | ✔ promoted |
| R2-ENGINE-5481 | static analysis | ✔ promoted |
| R2-ENGINE-5482 | static analysis | ✔ promoted |
| R2-ENGINE-5483 | static analysis | ✔ promoted |
| R2-ENGINE-5484 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-5485 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-5486 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-5487 | static analysis | ✔ promoted |
| R2-ENGINE-5460 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5461 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5462 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5463 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5464 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5465 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5466 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5467 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5500 | static analysis | ✔ promoted |
| R2-ENGINE-5501 | static analysis | ✔ promoted |
| R2-ENGINE-5502 | static analysis | ✔ promoted |
| R2-ENGINE-5503 | static analysis | ✔ promoted |
| R2-ENGINE-5504 | static analysis | ✔ promoted |
| R2-ENGINE-5505 | mixed | ✔ promoted |
| R2-ENGINE-5506 | static analysis | ✔ promoted |
| R2-ENGINE-5507 | static analysis | ✔ promoted (amended) |
| R2-ENGINE-5508 | static analysis | ✔ promoted |
| R2-ENGINE-5550 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5551 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5552 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5553 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5554 | static analysis | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-5555 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5556 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5557 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5558 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5559 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5580 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5581 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5582 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5583 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5584 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5585 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5586 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5587 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5588 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5589 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-5640 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5641 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5642 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5643 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5644 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5645 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5646 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5610 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5611 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5612 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5613 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5614 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5615 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5616 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5617 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5618 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5619 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5620 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5621 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5670 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5671 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5672 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5673 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5674 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5675 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5676 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5677 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5700 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5701 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5702 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5703 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5704 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5705 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5706 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5707 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5708 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5709 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5710 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5711 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5712 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5713 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5714 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5715 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5716 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5717 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5718 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5719 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5720 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5721 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5730 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5731 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5732 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5733 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5734 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5735 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5736 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5737 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5738 | static analysis | ● active (branch candidate, amended) |
| R2-ENGINE-5739 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5740 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5741 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5742 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5743 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5744 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5745 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5746 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5747 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5748 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5749 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5750 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5751 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5752 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5753 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5754 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5760 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5761 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5762 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5763 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5764 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5765 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5766 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5767 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5768 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5769 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5770 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5771 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5772 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5773 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5774 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5775 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5776 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5777 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5778 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5790 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5791 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5792 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5793 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5794 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5795 | mixed | ● active (branch candidate) |
| R2-ENGINE-5796 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5797 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5798 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5799 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5800 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-5801 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5803 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5804 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5805 | mixed | ● active (branch candidate) |
| R2-ENGINE-5806 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5807 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5808 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5809 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5810 | mixed | ● active (branch candidate) |
| R2-ENGINE-5820 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5821 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5822 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5823 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5824 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5825 | static analysis | ● active (amended, partially retracted, branch candidate) |
| R2-ENGINE-5826 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5827 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5828 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5829 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5830 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5831 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5832 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5833 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5834 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5835 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5836 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5837 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5838 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5839 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5840 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5841 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5842 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5843 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6080 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6081 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6082 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6083 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6084 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6085 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6086 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6087 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6088 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6089 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6090 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-6091 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6092 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6093 | static analysis | ● active (branch candidate) |
| R2-ENGINE-6094 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5960 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5961 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5962 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5963 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5964 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5965 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5966 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5967 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5968 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5969 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5970 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5971 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5972 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5973 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5974 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5930 | mixed | ● active (branch candidate) |
| R2-ENGINE-5931 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5932 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5933 | mixed | ● active (branch candidate) |
| R2-ENGINE-5934 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5935 | mixed | ● active (branch candidate) |
| R2-ENGINE-5936 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5937 | mixed | ● active (amended, branch candidate) |
| R2-ENGINE-5938 | mixed | ● active (branch candidate) |
| R2-ENGINE-5939 | static analysis | ● active (branch candidate) |
| R2-ENGINE-5940 | mixed | ● active (partially retracted, amended, branch candidate) |
| R2-ENGINE-5941 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-5942 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7937 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7938 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7947 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7948 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7949 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7950 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7060 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7061 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7062 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7063 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7064 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7065 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7066 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7067 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7068 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7069 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7070 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7140 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7141 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7142 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7143 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7144 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7145 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7146 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7147 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7148 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7149 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7150 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7151 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7640 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-7641 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-7642 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-7643 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-ENGINE-7684 | static analysis | ✔ promoted |
| R2-ENGINE-7685 | static analysis | ✔ promoted |
| R2-ENGINE-7686 | static analysis | ✔ promoted |
| R2-ENGINE-7687 | static analysis | ✔ promoted |
| R2-ENGINE-7738 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7739 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7740 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7741 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7742 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7708 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7709 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7710 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7711 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7712 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7713 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7714 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7715 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7716 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7717 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7718 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7719 | static analysis | ● active (amended, branch candidate) |
| R2-ENGINE-7720 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7853 | static analysis | ● active |
| R2-ENGINE-7854 | static analysis | ● active |
| R2-ENGINE-7855 | static analysis | ● active |
| R2-ENGINE-7856 | static analysis | ● active |
| R2-ENGINE-7857 | static analysis | ● active |
| R2-ENGINE-7858 | static analysis | ● active |
| R2-ENGINE-7859 | static analysis | ● active |
| R2-ENGINE-7860 | static analysis | ● active |
| R2-ENGINE-7861 | static analysis | ● active |
| R2-ENGINE-7862 | static analysis | ● active |
| R2-ENGINE-7863 | static analysis | ● active |
| R2-ENGINE-7864 | static analysis | ● active |
| R2-ENGINE-7865 | static analysis | ● active |
| R2-ENGINE-7877 | static analysis | ● active |
| R2-ENGINE-7878 | mixed | ● active |
| R2-ENGINE-7879 | static analysis | ● active |
| R2-ENGINE-7880 | static analysis | ● active |
| R2-ENGINE-7881 | mixed | ● active |
| R2-ENGINE-7901 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7902 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7903 | static analysis | ● active (branch candidate) |
| R2-ENGINE-7961 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-7962 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-7963 | static analysis | ✔ promoted (branch candidate) |
| R2-ENGINE-7904 | static analysis | ● active (branch candidate) |

## Ledger rom2-session

| ID | Method | Status |
|---|---|---|
| R2-SESSION-1249 | static analysis | ● active (branch candidate) |
| R2-SESSION-1250 | static analysis | ● active (branch candidate) |
| R2-SESSION-1251 | static analysis | ● active (branch candidate) |
| R2-SESSION-1223 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1075 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1076 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1077 | static analysis | ● active (branch candidate) |
| R2-SESSION-1078 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1079 | static analysis | ● active (branch candidate) |
| R2-SESSION-1107 | static analysis | ● active (branch candidate) |
| R2-SESSION-1091 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1092 | static analysis | ● active (branch candidate) |
| R2-SESSION-1115 | static analysis | ● active (branch candidate) |
| R2-SESSION-1043 | static analysis | ● active (branch candidate) |
| R2-SESSION-1044 | static analysis | ● active (branch candidate) |
| R2-SESSION-1045 | static analysis | ● active (branch candidate) |
| R2-SESSION-1035 | static analysis | ● active (branch candidate) |
| R2-SESSION-1036 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1037 | static analysis | ● active (branch candidate) |
| R2-SESSION-1038 | static analysis | ● active (branch candidate) |
| R2-SESSION-979 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-980 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-981 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1011 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1012 | static analysis | ● active (branch candidate) |
| R2-SESSION-1013 | static analysis | ● active (branch candidate) |
| R2-SESSION-1014 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1015 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-1016 | static analysis | ● active (branch candidate) |
| R2-SESSION-1017 | static analysis | ● active (branch candidate) |
| R2-SESSION-1018 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-995 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-996 | static analysis | ● active (branch candidate, amended) |
| R2-SESSION-997 | static analysis | ● active (branch candidate) |
| R2-SESSION-922 | static analysis | ● active (amended) |
| R2-SESSION-923 | static analysis | ● active |
| R2-SESSION-924 | static analysis | ● active |
| R2-SESSION-925 | static analysis | ● active (amended) |
| R2-SESSION-926 | static analysis | ● active (amended) |
| R2-SESSION-927 | static analysis | ● active |
| R2-SESSION-928 | static analysis | ● active |
| R2-SESSION-916 | static analysis | ● active (branch candidate) |
| R2-SESSION-938 | static analysis | ● active (branch candidate) |
| R2-SESSION-939 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-940 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-941 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-900 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-910 | static analysis | ● active (branch candidate) |
| R2-SESSION-560 | static analysis | ● active (amended) |
| R2-SESSION-561 | static analysis | ● active (amended) |
| R2-SESSION-562 | static analysis | ● active (amended) |
| R2-SESSION-563 | static analysis | ● active (amended) |
| R2-SESSION-384 | static analysis | ● active (branch candidate) |
| R2-SESSION-390 | mixed | ● active (branch candidate) |
| R2-SESSION-001 | static analysis | ● active |
| R2-SESSION-002 | static analysis | ● active |
| R2-SESSION-003 | static analysis | ✔ promoted |
| R2-SESSION-004 | static analysis | ● active |
| R2-SESSION-005 | static analysis | ● active (amended) |
| R2-SESSION-006 | static analysis | ● active |
| R2-SESSION-007 | static analysis | ● active |
| R2-SESSION-008 | mixed | ● active |
| R2-SESSION-009 | static analysis | ● active |
| R2-SESSION-010 | static analysis | ✔ promoted |
| R2-SESSION-017 | static analysis | ✔ promoted (amended) |
| R2-SESSION-018 | static analysis | ✔ promoted (amended) |
| R2-SESSION-019 | static analysis | ✔ promoted (amended) |
| R2-SESSION-020 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-021 | static analysis | ✔ promoted (amended) |
| R2-SESSION-022 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-023 | static analysis | ● active (partially retracted) |
| R2-SESSION-031 | static analysis | ● active (branch candidate) |
| R2-SESSION-032 | static analysis | ● active (branch candidate) |
| R2-SESSION-033 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-034 | static analysis | ● active (branch candidate) |
| R2-SESSION-035 | static analysis | ● active (branch candidate) |
| R2-SESSION-036 | static analysis | ● active (branch candidate) |
| R2-SESSION-037 | static analysis | ● active (branch candidate) |
| R2-SESSION-047 | static analysis | ● active |
| R2-SESSION-048 | static analysis | ● active |
| R2-SESSION-049 | static analysis | ● active |
| R2-SESSION-050 | static analysis | ● active |
| R2-SESSION-051 | static analysis | ● active (amended) |
| R2-SESSION-052 | static analysis | ● active (amended) |
| R2-SESSION-059 | static analysis | ● active |
| R2-SESSION-060 | static analysis | ● active (amended) |
| R2-SESSION-067 | static analysis | ● active |
| R2-SESSION-068 | static analysis | ● active (amended) |
| R2-SESSION-071 | static analysis | ● active (amended) |
| R2-SESSION-072 | static analysis | ● active (amended) |
| R2-SESSION-075 | observation | ● active (branch candidate) |
| R2-SESSION-076 | observation | ● active (branch candidate) |
| R2-SESSION-077 | observation | ● active (branch candidate) |
| R2-SESSION-078 | observation | ● active (branch candidate) |
| R2-SESSION-079 | observation | ● active (branch candidate) |
| R2-SESSION-083 | mixed | ✔ promoted (amended) |
| R2-SESSION-091 | mixed | ✔ promoted |
| R2-SESSION-099 | static analysis | ✔ promoted |
| R2-SESSION-100 | mixed | ✔ promoted |
| R2-SESSION-101 | mixed | ✔ promoted (amended) |
| R2-SESSION-107 | mixed | ✔ promoted |
| R2-SESSION-108 | mixed | ✔ promoted (amended) |
| R2-SESSION-109 | mixed | ✔ promoted |
| R2-SESSION-110 | static analysis | ✔ promoted |
| R2-SESSION-111 | static analysis | ✔ promoted |
| R2-SESSION-112 | static analysis | ✔ promoted |
| R2-SESSION-113 | static analysis | ✔ promoted |
| R2-SESSION-114 | mixed | ✔ promoted |
| R2-SESSION-115 | mixed | ● active (branch candidate) |
| R2-SESSION-123 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-127 | static analysis | ● active (branch candidate) |
| R2-SESSION-128 | mixed | ● active (branch candidate) |
| R2-SESSION-131 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-135 | static analysis | ● active (branch candidate, amended) |
| R2-SESSION-136 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-140 | static analysis | ● active (branch candidate) |
| R2-SESSION-144 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-145 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-146 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-147 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-148 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-150 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-152 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-153 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-154 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-155 | static analysis | ● active (branch candidate) |
| R2-SESSION-156 | static analysis | ● active (branch candidate) |
| R2-SESSION-157 | static analysis | ● active (branch candidate, amended) |
| R2-SESSION-158 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-161 | static analysis | ● active (amended) |
| R2-SESSION-162 | static analysis | ● active (amended) |
| R2-SESSION-163 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-164 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-165 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-169 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-173 | mixed | ● active |
| R2-SESSION-174 | mixed | ● active (amended) |
| R2-SESSION-177 | static analysis | ● active (amended) |
| R2-SESSION-185 | static analysis | ● active (amended) |
| R2-SESSION-179 | static analysis | ● active (amended) |
| R2-SESSION-187 | static analysis | ● active (amended) |
| R2-SESSION-188 | static analysis | ● active (amended) |
| R2-SESSION-191 | mixed | ● active (amended) |
| R2-SESSION-195 | static analysis | ● active (amended) |
| R2-SESSION-196 | static analysis | ● active (amended) |
| R2-SESSION-198 | static analysis | ● active (amended) |
| R2-SESSION-199 | static analysis | ● active |
| R2-SESSION-201 | mixed | ● active |
| R2-SESSION-202 | static analysis | ● active (amended) |
| R2-SESSION-203 | mixed | ● active |
| R2-SESSION-204 | mixed | ● active |
| R2-SESSION-205 | mixed | ● active |
| R2-SESSION-206 | mixed | ● active |
| R2-SESSION-207 | mixed | ● active |
| R2-SESSION-208 | mixed | ● active |
| R2-SESSION-213 | mixed | ● active |
| R2-SESSION-214 | mixed | ● active |
| R2-SESSION-215 | mixed | ● active |
| R2-SESSION-216 | mixed | ● active (amended) |
| R2-SESSION-217 | mixed | ● active |
| R2-SESSION-218 | mixed | ● active |
| R2-SESSION-221 | observation | ● active |
| R2-SESSION-227 | observation | ● active (amended) |
| R2-SESSION-228 | observation | ● active (amended) |
| R2-SESSION-229 | observation | ● active |
| R2-SESSION-230 | observation | ● active |
| R2-SESSION-231 | observation | ● active |
| R2-SESSION-233 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-234 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-235 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-236 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-237 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-SESSION-238 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-244 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-245 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-254 | static analysis | ● active (branch candidate) |
| R2-SESSION-255 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-259 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-260 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-265 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-266 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-273 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-274 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-283 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-284 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-285 | static analysis | ● active (branch candidate) |
| R2-SESSION-286 | static analysis | ● active (branch candidate) |
| R2-SESSION-287 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-293 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-294 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-295 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-296 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-297 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-298 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-301 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-302 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-310 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-311 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-312 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-313 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-304 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-SESSION-305 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-306 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-314 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-318 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-SESSION-320 | mixed | ● active (branch candidate) |
| R2-SESSION-321 | static analysis | ● active (branch candidate) |
| R2-SESSION-322 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-323 | mixed | ● active (branch candidate) |
| R2-SESSION-324 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-325 | static analysis | ● active (branch candidate, amended) |
| R2-SESSION-326 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-327 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-329 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-328 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-330 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-335 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-336 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-337 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-338 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-339 | mixed | ● active (branch candidate) |
| R2-SESSION-340 | mixed | ● active (amended, branch candidate) |
| R2-SESSION-341 | mixed | ✔ promoted (amended, branch candidate) |
| R2-SESSION-342 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-343 | mixed | ✔ promoted (branch candidate, amended) |
| R2-SESSION-344 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-348 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-350 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-351 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-352 | mixed | ● active (branch candidate) |
| R2-SESSION-356 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-360 | mixed | ✔ promoted (branch candidate, amended) |
| R2-SESSION-346 | mixed | ● active (branch candidate) |
| R2-SESSION-358 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-362 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-363 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-374 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-375 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-410 | static analysis | ● active (amended) |
| R2-SESSION-411 | mixed | ● active |
| R2-SESSION-366 | mixed | ✔ promoted |
| R2-SESSION-367 | static analysis | ✔ promoted (amended) |
| R2-SESSION-368 | static analysis | ✔ promoted (amended) |
| R2-SESSION-416 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-417 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-486 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-506 | mixed | ✔ promoted (branch candidate) |
| R2-SESSION-507 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-502 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-503 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-512 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-513 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-514 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-515 | static analysis | ✔ promoted (branch candidate) |
| R2-SESSION-516 | static analysis | ✔ promoted (amended, branch candidate) |
| R2-SESSION-517 | static analysis | ✔ promoted (branch candidate, amended) |
| R2-SESSION-530 | static analysis | ● active (branch candidate) |
| R2-SESSION-531 | static analysis | ● active (branch candidate) |
| R2-SESSION-532 | static analysis | ● active (amended) |
| R2-SESSION-533 | static analysis | ● active (branch candidate) |
| R2-SESSION-534 | static analysis | ● active (branch candidate) |
| R2-SESSION-575 | static analysis | ● active (branch candidate) |
| R2-SESSION-576 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-577 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-578 | static analysis | ● active (branch candidate) |
| R2-SESSION-595 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-596 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-597 | static analysis | ● active (branch candidate) |
| R2-SESSION-598 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-599 | static analysis | ● active (branch candidate, amended) |
| R2-SESSION-600 | static analysis | ● active (amended, branch candidate) |
| R2-SESSION-635 | static analysis | ● active (amended) |
| R2-SESSION-660 | static analysis | ● active |
| R2-SESSION-661 | static analysis | ● active |
| R2-SESSION-662 | static analysis | ● active (amended) |
| R2-SESSION-663 | static analysis | ● active (amended) |
| R2-SESSION-664 | static analysis | ● active (amended) |
| R2-SESSION-665 | static analysis | ● active (amended) |
| R2-SESSION-666 | static analysis | ● active (amended) |
| R2-SESSION-690 | static analysis | ● active (amended) |
| R2-SESSION-774 | static analysis | ● active |
| R2-SESSION-775 | static analysis | ● active (amended) |
| R2-SESSION-776 | static analysis | ● active (amended) |
| R2-SESSION-777 | static analysis | ● active |
| R2-SESSION-778 | static analysis | ● active (amended) |
| R2-SESSION-779 | static analysis | ● active (amended) |
| R2-SESSION-670 | static analysis | ● active (amended, partially retracted) |
| R2-SESSION-671 | static analysis | ● active (amended) |
| R2-SESSION-672 | static analysis | ● active (amended, partially retracted) |
| R2-SESSION-890 | static analysis | ● active (amended) |
| R2-SESSION-891 | static analysis | ● active |
| R2-SESSION-1123 | static analysis | ● active (branch candidate) |
| R2-SESSION-1277 | static analysis | ✔ promoted (amended, partially retracted) |
| R2-SESSION-1278 | static analysis | ✔ promoted |
| R2-SESSION-1283 | static analysis | ● active (branch candidate) |
| R2-SESSION-1291 | mixed | ✔ promoted |
| R2-SESSION-1292 | static analysis | ✔ promoted |

## Ledger sav

| ID | Method | Status |
|---|---|---|
| SAV-994 | static analysis | ✔ promoted |
| SAV-995 | static analysis | ✔ promoted |
| SAV-996 | static analysis | ✔ promoted |
| SAV-997 | static analysis | ✔ promoted |
| SAV-998 | mixed | ✔ promoted |
| SAV-982 | static analysis | ✔ promoted |
| SAV-983 | static analysis | ✔ promoted |
| SAV-984 | static analysis | ✔ promoted |
| SAV-970 | static analysis | ✔ promoted |
| SAV-971 | static analysis | ✔ promoted |
| SAV-972 | static analysis | ✔ promoted |
| SAV-934 | static analysis | ✔ promoted |
| SAV-935 | static analysis | ✔ promoted |
| SAV-936 | static analysis | ✔ promoted |
| SAV-958 | static analysis | ✔ promoted |
| SAV-959 | static analysis | ✔ promoted |
| SAV-960 | static analysis | ✔ promoted |
| SAV-961 | static analysis | ✔ promoted |
| SAV-962 | static analysis | ✔ promoted |
| SAV-926 | static analysis | ✔ promoted |
| SAV-927 | static analysis | ✔ promoted |
| SAV-928 | static analysis | ✔ promoted |
| SAV-929 | static analysis | ✔ promoted |
| SAV-930 | static analysis | ✔ promoted |
| SAV-931 | mixed | ✔ promoted |
| SAV-932 | mixed | ✔ promoted |
| SAV-918 | static analysis | ✔ promoted |
| SAV-919 | static analysis | ✔ promoted |
| SAV-920 | mixed | ✔ promoted |
| SAV-914 | static analysis | ✔ promoted |
| SAV-915 | static analysis | ✔ promoted |
| SAV-916 | static analysis | ✔ promoted |
| SAV-906 | static analysis | ✔ promoted |
| SAV-907 | static analysis | ✔ promoted |
| SAV-908 | static analysis | ✔ promoted |
| SAV-909 | static analysis | ✔ promoted (amended) |
| SAV-910 | static analysis | ✔ promoted |
| SAV-898 | static analysis | ✔ promoted |
| SAV-899 | static analysis | ✔ promoted |
| SAV-900 | mixed | ✔ promoted |
| SAV-890 | static analysis | ✔ promoted |
| SAV-891 | static analysis | ✔ promoted |
| SAV-892 | static analysis | ✔ promoted |
| SAV-893 | mixed | ✔ promoted |
| SAV-MOVRATE-866 | static analysis | ✔ promoted |
| SAV-854 | static analysis | ✔ promoted |
| SAV-855 | static analysis | ✔ promoted |
| SAV-842 | static analysis | ✔ promoted |
| SAV-843 | static analysis | ✔ promoted |
| SAV-844 | static analysis | ✔ promoted |
| SAV-845 | static analysis | ✔ promoted |
| SAV-846 | static analysis | ✔ promoted |
| SAV-847 | static analysis | ✔ promoted |
| SAV-848 | mixed | ✔ promoted |
| SAV-PLAYERIDENT-830 | static analysis | ✔ promoted (amended) |
| SAV-PLAYERPOP-831 | mixed | ✔ promoted (amended) |
| SAV-SACKENTRY-590 | static analysis | ✔ promoted |
| SAV-SACKREMOVE-591 | static analysis | ✔ promoted |
| SAV-SACKPLANES-592 | static analysis | ✔ promoted |
| SAV-SACKCALLER-593 | static analysis | ✔ promoted |
| SAV-CELLENTRY-582 | static analysis | ✔ promoted |
| SAV-CELLFAIL-583 | static analysis | ✔ promoted (amended) |
| SAV-CELLLEAVE-584 | static analysis | ✔ promoted |
| SAV-CROSSNEXT-585 | static analysis | ✔ promoted (amended) |
| SAV-GRPNEW-576 | static analysis | ✔ promoted |
| SAV-GRPALLOC-577 | static analysis | ✔ promoted |
| SAV-GRPCMD-578 | static analysis | ✔ promoted |
| SAV-GRPFIRSTSAVE-579 | static analysis | ✔ promoted |
| SAV-GRPDISPATCH-568 | static analysis | ✔ promoted |
| SAV-GRPMUTATE-569 | static analysis | ✔ promoted |
| SAV-GRPPATROL-570 | static analysis | ✔ promoted |
| SAV-PATROLCURSOR-571 | static analysis | ✔ promoted |
| SAV-GRPSAVENEXT-572 | static analysis | ✔ promoted |
| SAV-GRPLOAD-560 | static analysis | ✔ promoted |
| SAV-GRPOWNER-561 | static analysis | ✔ promoted (amended) |
| SAV-GRPIDENT-562 | static analysis | ✔ promoted |
| SAV-GRPAI-563 | static analysis | ✔ promoted |
| SAV-EQUIPORDER-552 | static analysis | ✔ promoted (amended) |
| SAV-EQUIPEFFECT-553 | static analysis | ✔ promoted |
| SAV-EQUIPCALL-554 | static analysis | ✔ promoted |
| SAV-EQUIPOBS-555 | static analysis | ✔ promoted |
| SAV-ACTORBIND-544 | static analysis | ✔ promoted (amended) |
| SAV-ACTORDISPLAY-545 | static analysis | ✔ promoted (amended) |
| SAV-ACTORCTOR-546 | static analysis | ✔ promoted |
| SAV-ACTORINPUT-547 | static analysis | ✔ promoted (amended, superseded) |
| SAV-ACTORLIMIT-548 | static analysis | ✔ promoted |
| SAV-MINCHILD-536 | observation | ✔ promoted |
| SAV-REGENWIDTH-528 | static analysis | ✔ promoted |
| SAV-REGENSTORE-529 | static analysis | ✔ promoted |
| SAV-REGENFAULT-530 | static analysis | ✔ promoted |
| SAV-REGENORDER-531 | static analysis | ✔ promoted |
| SAV-REGENWIRE-532 | static analysis | ✔ promoted |
| SAV-CITYMOVE-512 | static analysis | ✔ promoted |
| SAV-CITYSALE-513 | static analysis | ✔ promoted |
| SAV-CITYRETURN-514 | static analysis | ✔ promoted (amended) |
| SAV-CITYDERIVE-515 | static analysis | ✔ promoted |
| SAV-CITYSTORE-516 | static analysis | ✔ promoted |
| SAV-CHILDBOUNDARY-496 | observation | ✔ promoted |
| SAV-HUMALLOC-504 | static analysis | ✔ promoted |
| SAV-HUMNEW-505 | static analysis | ✔ promoted (amended) |
| SAV-HUMSEL-506 | mixed | ✔ promoted |
| SAV-HUMNEWSAVE-507 | static analysis | ✔ promoted |
| SAV-WHEADINIT-520 | static analysis | ✔ promoted |
| SAV-WHEADLOAD-521 | static analysis | ✔ promoted |
| SAV-WHEADMAP-522 | static analysis | ✔ promoted |
| SAV-WHEADHERO-523 | static analysis | ✔ promoted |
| SAV-WHEADWATCH-524 | static analysis | ✔ promoted |
| SAV-WHEADLIMIT-525 | static analysis | ✔ promoted |
| SAV-INITGUARD-488 | observation | ✔ promoted |
| SAV-HUMRUNTIME-476 | static analysis | ✔ promoted |
| SAV-HUMRUN-444 | mixed | ✔ promoted |
| SAV-HUMLOAD-445 | static analysis | ✔ promoted |
| SAV-HUMFOLD-446 | static analysis | ✔ promoted |
| SAV-HUMEQUIP-447 | static analysis | ✔ promoted |
| SAV-HUMMUT-448 | static analysis | ✔ promoted |
| SAV-HUMGAPS-449 | static analysis | ✔ promoted |
| SAV-HUMRESUME-460 | static analysis | ✔ promoted (amended, superseded) |
| SAV-HUMPROJECT-461 | static analysis | ✔ promoted |
| SAV-HUMTICK-462 | static analysis | ✔ promoted |
| SAV-HUMSTRIKE-463 | static analysis | ✔ promoted |
| SAV-HUMINDEX-464 | static analysis | ✔ promoted |
| SAV-HUMFIRST-465 | mixed | ✔ promoted |
| SAV-HDR-001 | mixed | ● active (amended, superseded) |
| SAV-VER-002 | static analysis | ● active (amended, partially retracted) |
| SAV-PTR-003 | mixed | ● active (amended) |
| SAV-EMB-004 | mixed | ● active (amended, partially retracted) |
| SAV-MAP-005 | mixed | ● active (amended) |
| SAV-UNK-006 | mixed | ● active (amended) |
| SAV-PACK-007 | mixed | ● active (amended) |
| SAV-SIZE-008 | mixed | ● active (amended) |
| SAV-EXT-009 | mixed | ● active (amended) |
| SAV-STREAM-010 | mixed | ● active (amended) |
| SAV-BLOCK-011 | static analysis | ● active (amended) |
| SAV-BLOCK-012 | static analysis | ● active |
| SAV-STREAM-013 | mixed | ● active (amended, superseded) |
| SAV-OBJ-014 | mixed | ● active (amended) |
| SAV-ID-015 | static analysis | ● active (amended) |
| SAV-OBJ-016 | static analysis | ● active (amended) |
| SAV-CELLREC-017 | static analysis | ● active (amended) |
| SAV-TAIL-018 | static analysis | ● active (amended, superseded) |
| SAV-FRAME-021 | static analysis | ● active |
| SAV-CODEC-022 | static analysis | ● active |
| SAV-SHAPE-023 | static analysis | ● active (amended) |
| SAV-ROSTER-024 | static analysis | ● active (amended) |
| SAV-HEAD-025 | static analysis | ● active (amended) |
| SAV-TRAIL-026 | static analysis | ● active |
| SAV-FLAG-027 | static analysis | ● active |
| SAV-PLAYER-028 | static analysis | ● active |
| SAV-OBF-029 | static analysis | ● active |
| SAV-CITY-030 | static analysis | ● active |
| SAV-SESS-031 | static analysis | ● active (amended) |
| SAV-CELLREC-032 | static analysis | ● active (amended, superseded) |
| SAV-CLASS-033 | static analysis | ● active |
| SAV-TOKEN-034 | static analysis | ● active (amended) |
| SAV-PTRMAP-035 | static analysis | ● active (partially retracted) |
| SAV-MEMBER-036 | static analysis | ● active (amended, superseded) |
| SAV-BLDG-037 | static analysis | ● active (partially retracted) |
| SAV-OBFCEN-038 | static analysis | ● active |
| SAV-EMBED-039 | static analysis | ● active |
| SAV-WLIST-040 | static analysis | ● active |
| SAV-SPELLBK-041 | static analysis | ● active |
| SAV-DIARY-042 | static analysis | ● active |
| SAV-HUMAN-043 | static analysis | ● active |
| SAV-SPELL-044 | static analysis | ● active |
| SAV-UNITLEN-045 | static analysis | ● active |
| SAV-EFFCHAIN-046 | static analysis | ● active (amended, partially retracted) |
| SAV-SERPOP-047 | mixed | ● active (amended) |
| SAV-OWNER-048 | static analysis | ● active |
| SAV-UNITFLD-049 | static analysis | ● active (amended) |
| SAV-CARRY-050 | static analysis | ● active (amended, partially retracted) |
| SAV-DEATH-051 | static analysis | ● active (amended, partially retracted) |
| SAV-TOPLVL-052 | static analysis | ● active (amended, partially retracted) |
| SAV-DOC-053 | static analysis | ● active (amended, partially retracted) |
| SAV-PLDIARY-054 | static analysis | ● active |
| SAV-SEEN-055 | static analysis | ✖ retracted |
| SAV-TERRKEY-056 | static analysis | ● active |
| SAV-LOAD-057 | static analysis | ● active |
| SAV-GRPORD-058 | static analysis | ● active |
| SAV-HERO-059 | static analysis | ● active |
| SAV-GRPFLD-060 | static analysis | ● active (amended) |
| SAV-FOG-061 | static analysis | ● active |
| SAV-TAILEXT-062 | static analysis | ● active (amended) |
| SAV-HEROXP-063 | static analysis | ● active (amended) |
| SAV-HEROSKILL-064 | static analysis | ● active |
| SAV-HEROID-065 | mixed | ● active |
| SAV-CAMPTAIL-070 | static analysis | ✔ promoted |
| SAV-CAMPPROG-071 | mixed | ✔ promoted |
| SAV-CAMPPOS-072 | static analysis | ✔ promoted |
| SAV-CAMPMARK-073 | static analysis | ● active (partially retracted) |
| SAV-TOKENPOS-074 | static analysis | ● active (amended) |
| SAV-TOKENPTR-075 | static analysis | ● active (amended) |
| SAV-CAMPAIGN-076 | mixed | ● active |
| SAV-CAMPAIGN-077 | static analysis | ● active |
| SAV-CAMPAIGN-078 | static analysis | ● active |
| SAV-CAMPAIGN-079 | static analysis | ● active |
| SAV-CAMPAIGN-080 | static analysis | ● active |
| SAV-CAMPAIGN-081 | mixed | ● active |
| SAV-CAMPAIGN-082 | mixed | ● active |
| SAV-CAMPAIGN-083 | mixed | ● active |
| SAV-CAMPAIGN-084 | mixed | ● active |
| SAV-CAMPAIGN-085 | mixed | ● active |
| SAV-CAMPAIGN-086 | static analysis | ● active (amended, superseded) |
| SAV-CAMPAIGN-087 | mixed | ● active |
| SAV-CAMPAIGN-088 | static analysis | ● active |
| SAV-CELLLOAD-108 | static analysis | ● active (amended) |
| SAV-CELLLOAD-109 | static analysis | ● active |
| SAV-CELLLOAD-110 | static analysis | ● active |
| SAV-CELLLOAD-111 | static analysis | ● active (amended) |
| SAV-CELLLOAD-112 | static analysis | ● active |
| SAV-CELLLOAD-113 | mixed | ● active |
| SAV-TOKENLOAD-092 | static analysis | ● active |
| SAV-TOKENLOAD-093 | static analysis | ● active |
| SAV-TOKENLOAD-094 | static analysis | ● active |
| SAV-TOKENLOAD-095 | mixed | ● active |
| SAV-TOKENLOAD-096 | mixed | ● active |
| SAV-DEADLOAD-124 | static analysis | ● active |
| SAV-DEADLOAD-125 | static analysis | ✔ promoted |
| SAV-DEADLOAD-126 | mixed | ✔ promoted |
| SAV-DEADLOAD-127 | mixed | ● active |
| SAV-DEADLOAD-128 | mixed | ● active |
| SAV-DEADLOAD-129 | static analysis | ● active |
| SAV-DEADLOAD-130 | mixed | ✔ promoted |
| SAV-DEADLOAD-131 | static analysis | ● active |
| SAV-DEADLOAD-132 | mixed | ● active (amended) |
| SAV-POSLOAD-140 | static analysis | ✔ promoted |
| SAV-UNITPROG-156 | static analysis | ✔ promoted (amended) |
| SAV-UNITCORP-157 | mixed | ● active |
| SAV-TAGSCAN-158 | mixed | ● active |
| SAV-CLASSSER-172 | static analysis | ● active |
| SAV-CLASSSER-173 | static analysis | ● active |
| SAV-CLASSSER-174 | static analysis | ● active |
| SAV-CLASSSER-175 | static analysis | ● active |
| SAV-CLASSSER-176 | static analysis | ● active |
| SAV-CLASSSER-177 | mixed | ● active |
| SAV-CONTSER-188 | mixed | ● active (amended) |
| SAV-CONTSER-189 | static analysis | ● active |
| SAV-CONTSER-190 | mixed | ● active |
| SAV-CONTSER-191 | mixed | ● active |
| SAV-CONTSER-192 | mixed | ● active |
| SAV-CONTSER-193 | static analysis | ● active |
| SAV-CONTSER-194 | mixed | ● active |
| SAV-PRODROOT-204 | static analysis | ● active |
| SAV-PRODPOP-205 | static analysis | ● active (amended) |
| SAV-PRODGEN-206 | static analysis | ● active |
| SAV-PRODDIRECT-207 | mixed | ● active |
| SAV-LOADRESAVE-208 | mixed | ● active |
| SAV-PRODNOHIT-209 | mixed | ● active |
| SAV-POSTLOAD-220 | static analysis | ✔ promoted (partially retracted, amended) |
| SAV-POSTLOAD-221 | static analysis | ✔ promoted (partially retracted, superseded) |
| SAV-POSTLOAD-222 | static analysis | ✔ promoted |
| SAV-POSTLOAD-223 | static analysis | ✔ promoted |
| SAV-LABELTAIL-236 | static analysis | ● active |
| SAV-PHYSUFFIX-237 | static analysis | ● active |
| SAV-DECPAD-238 | mixed | ● active |
| SAV-EXTSURV-239 | mixed | ● active |
| SAV-WRITER-284 | observation | ● active |
| SAV-WORLDWRITER-316 | observation | ● active |
| SAV-ORIGLOAD-332 | mixed | ✔ promoted |
| SAV-ORIGCHOOSER-333 | static analysis | ✔ promoted (amended) |
| SAV-SAVEDIR-334 | static analysis | ✔ promoted |
| SAV-ORIGFAULT-335 | static analysis | ✔ promoted |
| SAV-FULLREAD-252 | observation | ✔ promoted |
| SAV-ARCHREL-253 | observation | ✔ promoted |
| SAV-IDCENSUS-254 | observation | ✔ promoted |
| SAV-READPOP-255 | observation | ✔ promoted |
| SAV-RECON-268 | mixed | ● active (amended, partially retracted) |
| SAV-RECON-269 | mixed | ● active |
| SAV-RECON-270 | mixed | ● active |
| SAV-SUFF-300 | mixed | ● active |
| SAV-SUFF-301 | mixed | ● active |
| SAV-SUFF-302 | mixed | ● active |
| SAV-SUFF-303 | mixed | ● active |
| SAV-FIRSTTICK-348 | static analysis | ● active |
| SAV-FIRSTTICK-349 | static analysis | ● active |
| SAV-FIRSTTICK-350 | mixed | ● active |
| SAV-BOUNDARY-364 | observation | ✔ promoted |
| SAV-SPELLBK-365 | observation | ✔ promoted |
| SAV-EFFECTGRAPH-366 | observation | ✔ promoted |
| SAV-BOUNDARY-367 | observation | ✔ promoted |
| SAV-WRITERAUDIT-380 | observation | ✔ promoted |
| SAV-ORIGWRITER-396 | observation | ✔ promoted |
| SAV-ORIGMIN-397 | observation | ✔ promoted |
| SAV-ORIGCANON-398 | observation | ✔ promoted |
| SAV-ORIGVALUE-399 | observation | ✔ promoted |
| SAV-ORIGMISSION-400 | observation | ✔ promoted |
| SAV-LIVEFIELD-412 | observation | ✔ promoted |
| SAV-LIVEPROD-413 | observation | ✔ promoted |
| SAV-LIVEREADER-414 | observation | ✔ promoted |
| SAV-LIVEPGD-415 | observation | ✔ promoted |
| SAV-PROJSTORE-428 | mixed | ✔ promoted |
| SAV-PROJLOAD-429 | static analysis | ✔ promoted (amended) |
| SAV-PROJCORP-430 | mixed | ✔ promoted (amended) |
| SAV-WORLDSTATE-431 | mixed | ✔ promoted |
| SAV-WORLDFRONT-432 | mixed | ✔ promoted |
| SAV-WORLDDIAG-433 | mixed | ✔ promoted |
| SAV-598 | static analysis | ✔ promoted |
| SAV-599 | static analysis | ✔ promoted |
| SAV-600 | static analysis | ✔ promoted |
| SAV-601 | mixed | ✔ promoted |
| SAV-602 | static analysis | ✔ promoted (amended) |
| SAV-606 | static analysis | ✔ promoted |
| SAV-607 | static analysis | ✔ promoted |
| SAV-608 | mixed | ✔ promoted (partially retracted) |
| SAV-609 | static analysis | ✔ promoted |
| SAV-614 | mixed | ✔ promoted |
| SAV-615 | mixed | ✔ promoted |
| SAV-616 | mixed | ✔ promoted |
| SAV-617 | static analysis | ✔ promoted |
| SAV-622 | mixed | ✔ promoted |
| SAV-623 | mixed | ✔ promoted |
| SAV-624 | mixed | ✔ promoted |
| SAV-625 | mixed | ✔ promoted |
| SAV-626 | mixed | ✔ promoted |
| SAV-627 | mixed | ✔ promoted |
| SAV-628 | static analysis | ✔ promoted |
| SAV-629 | static analysis | ✔ promoted |
| SAV-630 | static analysis | ✔ promoted |
| SAV-631 | static analysis | ✔ promoted (amended) |
| SAV-632 | static analysis | ✔ promoted |
| SAV-633 | static analysis | ✔ promoted |
| SAV-634 | static analysis | ✔ promoted |
| SAV-635 | mixed | ✔ promoted (amended) |
| SAV-636 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-646 | static analysis | ✔ promoted |
| SAV-647 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-648 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-649 | static analysis | ✔ promoted |
| SAV-650 | static analysis | ✔ promoted |
| SAV-651 | static analysis | ✔ promoted (partially retracted) |
| SAV-652 | static analysis | ✔ promoted (partially retracted) |
| SAV-653 | static analysis | ✔ promoted |
| SAV-654 | mixed | ✔ promoted |
| SAV-655 | mixed | ✔ promoted |
| SAV-656 | mixed | ✔ promoted |
| SAV-657 | static analysis | ✔ promoted |
| SAV-658 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-662 | static analysis | ✔ promoted |
| SAV-663 | static analysis | ✔ promoted |
| SAV-664 | static analysis | ✔ promoted (amended) |
| SAV-665 | static analysis | ✔ promoted |
| SAV-666 | static analysis | ✔ promoted (amended) |
| SAV-667 | static analysis | ✔ promoted (amended) |
| SAV-668 | static analysis | ✔ promoted (amended, partially retracted, superseded) |
| SAV-669 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-670 | static analysis | ✔ promoted |
| SAV-671 | static analysis | ✔ promoted |
| SAV-672 | static analysis | ✔ promoted (amended) |
| SAV-694 | static analysis | ✔ promoted (amended, branch candidate) |
| SAV-758 | static analysis | ✔ promoted |
| SAV-726 | static analysis | ✔ promoted (branch candidate, amended) |
| SAV-710 | static analysis | ✔ promoted (branch candidate) |
| SAV-711 | static analysis | ✔ promoted (branch candidate) |
| SAV-678 | static analysis | ✔ promoted (branch candidate, amended) |
| SAV-774 | static analysis | ● active |
| SAV-775 | static analysis | ● active (partially retracted) |
| SAV-776 | static analysis | ● active (amended, partially retracted) |
| SAV-790 | static analysis | ✔ promoted |
| SAV-791 | static analysis | ✔ promoted (amended) |
| SAV-792 | static analysis | ✔ promoted |
| SAV-793 | static analysis | ✔ promoted |
| SAV-794 | static analysis | ✔ promoted |
| SAV-795 | static analysis | ✔ promoted (amended) |
| SAV-796 | static analysis | ✔ promoted |
| SAV-797 | mixed | ✔ promoted |
| SAV-GRPORDER-806 | mixed | ● active |
| SAV-GRPLIST-807 | static analysis | ● active |
| SAV-TURNLOAD-822 | static analysis | ✔ promoted (amended) |
| SAV-946 | static analysis | ✔ promoted |
| SAV-947 | static analysis | ✔ promoted |
| SAV-948 | static analysis | ✔ promoted |
| SAV-949 | mixed | ✔ promoted |
| SAV-LOADREG-878 | static analysis | ✔ promoted (amended) |
| SAV-LOADHOOK-879 | static analysis | ✔ promoted |
| SAV-FIRSTMOVE-880 | static analysis | ✔ promoted |
| SAV-CASTCONT-1006 | static analysis | ● active |
| SAV-1010 | static analysis | ● active (partially retracted) |
| SAV-1011 | static analysis | ● active |
| SAV-SAVELABEL-1016 | static analysis | ● active |
| SAV-SAVELABEL-1017 | static analysis | ● active |
| SAV-SAVELABEL-1018 | mixed | ● active |
| SAV-1026 | static analysis | ● active |
| SAV-1027 | static analysis | ● active |
| SAV-1028 | static analysis | ● active |
| SAV-1029 | static analysis | ● active (amended) |
| SAV-1030 | static analysis | ● active |
| SAV-1031 | static analysis | ● active |
| SAV-1032 | static analysis | ● active |
| SAV-1033 | static analysis | ● active |
| SAV-1034 | static analysis | ● active |
| SAV-1037 | mixed | ● active (amended) |
| SAV-1042 | static analysis | ● active (amended) |
| SAV-1043 | static analysis | ● active (amended) |
| SAV-1047 | static analysis | ● active |
| SAV-1048 | static analysis | ● active |
| SAV-1050 | static analysis | ● active |
| SAV-1054 | static analysis | ● active |
| SAV-1055 | static analysis | ● active |
| SAV-1056 | static analysis | ● active |
| SAV-1058 | static analysis | ● active (partially retracted) |
| SAV-1059 | mixed | ● active |
| SAV-1060 | static analysis | ● active |
| SAV-1066 | static analysis | ● active |
| SAV-1068 | static analysis | ✔ promoted (amended) |
| SAV-1069 | static analysis | ✔ promoted |
| SAV-1070 | static analysis | ● active |
| SAV-1071 | static analysis | ● active |
| SAV-1074 | static analysis | ● active (amended) |
| SAV-1078 | static analysis | ● active |
| SAV-1079 | static analysis | ● active |
| SAV-1084 | static analysis | ● active |
| SAV-1085 | static analysis | ● active |
| SAV-1086 | mixed | ● active |
| SAV-1087 | static analysis | ● active |
| SAV-1088 | static analysis | ● active |
| SAV-1089 | static analysis | ● active |
| SAV-1091 | static analysis | ● active |
| SAV-1092 | static analysis | ● active |
| SAV-1093 | mixed | ● active |
| SAV-1094 | static analysis | ● active (amended) |
| SAV-1095 | static analysis | ● active (amended) |
| SAV-1096 | mixed | ● active (amended) |
| SAV-1097 | static analysis | ● active (amended) |
| SAV-1098 | mixed | ● active |
| SAV-1099 | mixed | ● active (partially retracted) |
| SAV-1100 | mixed | ● active (amended) |
| SAV-1101 | mixed | ● active (amended) |
| SAV-1102 | static analysis | ● active |
| SAV-1103 | static analysis | ● active |
| SAV-1104 | static analysis | ● active (amended) |
| SAV-1105 | static analysis | ● active (amended) |
| SAV-1106 | static analysis | ● active (amended, partially retracted) |
| SAV-1107 | static analysis | ● active |
| SAV-1111 | mixed | ● active |
| SAV-1112 | static analysis | ● active |
| SAV-1113 | static analysis | ● active |
| SAV-1114 | static analysis | ● active |
| SAV-1115 | static analysis | ● active |
| SAV-1116 | static analysis | ● active |
| SAV-1118 | static analysis | ● active (amended) |
| SAV-1119 | static analysis | ● active |
| SAV-1120 | mixed | ● active |
| SAV-1121 | mixed | ● active |
| SAV-1123 | static analysis | ● active (amended) |
| SAV-1125 | static analysis | ✔ promoted |
| SAV-1126 | static analysis | ✔ promoted |
| SAV-1127 | mixed | ✔ promoted |
| SAV-1128 | static analysis | ✔ promoted |
| SAV-1129 | static analysis | ● active (amended) |
| SAV-1130 | static analysis | ● active |
| SAV-1131 | static analysis | ● active |
| SAV-1132 | static analysis | ● active |
| SAV-1133 | static analysis | ● active |
| SAV-1134 | mixed | ● active |
| SAV-1135 | static analysis | ● active |
| SAV-1136 | static analysis | ● active |
| SAV-1137 | static analysis | ● active (amended, partially retracted) |
| SAV-1138 | static analysis | ● active |
| SAV-1139 | mixed | ● active |
| SAV-1140 | static analysis | ● active |
| SAV-1141 | mixed | ● active |
| SAV-1142 | static analysis | ● active |
| SAV-1143 | mixed | ● active (amended) |
| SAV-1144 | static analysis | ● active |
| SAV-1145 | static analysis | ● active (amended) |
| SAV-1146 | static analysis | ● active |
| SAV-1147 | static analysis | ● active |
| SAV-1149 | static analysis | ● active (amended) |
| SAV-1150 | static analysis | ● active (amended) |
| SAV-1151 | static analysis | ● active (amended) |
| SAV-1152 | mixed | ● active |
| SAV-1153 | static analysis | ● active (amended) |
| SAV-1154 | static analysis | ● active (amended) |
| SAV-1155 | static analysis | ● active (amended) |
| SAV-1156 | static analysis | ● active |
| SAV-1157 | static analysis | ● active |
| SAV-1159 | static analysis | ● active |
| HERO-MODDK-161 | static analysis | ● active |
| HERO-DKIDX-162 | static analysis | ● active |
| SAV-1161 | static analysis | ● active |
| SAV-1163 | mixed | ● active |
| SAV-1164 | mixed | ● active |
| SAV-1165 | static analysis | ● active |
| SAV-1166 | static analysis | ● active |
| SAV-1169 | static analysis | ● active |
| SAV-1170 | mixed | ● active |
| SAV-1171 | static analysis | ● active |
| SAV-1172 | static analysis | ● active (amended) |
| SAV-1173 | static analysis | ● active (amended) |
| SAV-1180 | static analysis | ✔ promoted |
| SAV-1188 | static analysis | ✔ promoted (amended) |
| SAV-1189 | static analysis | ✔ promoted (amended) |
| SAV-1190 | static analysis | ✔ promoted (amended) |
| SAV-1191 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-1192 | static analysis | ✔ promoted |
| SAV-1193 | static analysis | ✔ promoted (amended) |
| SAV-1194 | static analysis | ● active |
| SAV-1196 | static analysis | ✔ promoted |
| SAV-1197 | static analysis | ✔ promoted |
| SAV-1198 | static analysis | ✔ promoted |
| SAV-1199 | static analysis | ✔ promoted |
| SAV-1200 | static analysis | ✔ promoted |
| SAV-1201 | static analysis | ✔ promoted |
| SAV-1202 | static analysis | ✔ promoted (amended) |
| SAV-1291 | static analysis | ● active |
| SAV-1203 | static analysis | ✔ promoted (amended) |
| SAV-1204 | static analysis | ✔ promoted |
| SAV-1210 | mixed | ● active |
| SAV-1213 | static analysis | ✔ promoted (amended) |
| SAV-1214 | mixed | ✔ promoted |
| SAV-1218 | static analysis | ✔ promoted |
| SAV-1219 | static analysis | ✔ promoted |
| SAV-1220 | static analysis | ✔ promoted |
| SAV-1221 | mixed | ✔ promoted |
| SAV-1223 | mixed | ✔ promoted (amended) |
| SAV-1224 | mixed | ✔ promoted |
| SAV-1225 | mixed | ✔ promoted |
| SAV-1226 | mixed | ✔ promoted |
| SAV-1234 | static analysis | ● active (amended) |
| SAV-1242 | static analysis | ✔ promoted (branch candidate) |
| SAV-1243 | static analysis | ✔ promoted (branch candidate) |
| SAV-1244 | static analysis | ✔ promoted (branch candidate) |
| SAV-1245 | mixed | ✔ promoted (branch candidate) |
| SAV-1238 | static analysis | ● active (partially retracted) |
| SAV-1239 | static analysis | ● active (partially retracted) |
| SAV-1240 | static analysis | ● active (partially retracted) |
| SAV-1241 | static analysis | ● active (partially retracted) |
| SAV-1246 | static analysis | ● active (branch candidate, amended) |
| SAV-1307 | static analysis | ● active (branch candidate) |
| SAV-1308 | mixed | ● active (branch candidate, amended) |
| SAV-1311 | mixed | ● active (branch candidate) |
| SAV-1312 | static analysis | ● active (branch candidate, amended) |
| SAV-1248 | mixed | ✔ promoted |
| SAV-1249 | mixed | ✔ promoted |
| SAV-1250 | mixed | ✔ promoted |
| SAV-1251 | static analysis | ● active |
| SAV-1252 | static analysis | ● active |
| SAV-1254 | mixed | ● active (branch candidate) |
| SAV-1255 | mixed | ● active (branch candidate) |
| SAV-1256 | static analysis | ● active (branch candidate) |
| SAV-1257 | mixed | ● active (branch candidate) |
| SAV-1262 | static analysis | ● active (branch candidate) |
| SAV-1263 | static analysis | ● active (amended, branch candidate) |
| SAV-1264 | static analysis | ● active (branch candidate, amended) |
| SAV-1269 | static analysis | ● active (branch candidate) |
| SAV-1270 | static analysis | ● active (branch candidate) |
| SAV-1275 | static analysis | ● active (superseded, branch candidate) |
| SAV-1283 | static analysis | ● active |
| SAV-1284 | static analysis | ● active (amended) |
| SAV-1285 | static analysis | ● active |
| SAV-1299 | mixed | ✔ promoted |
| SAV-1300 | static analysis | ✔ promoted |
| SAV-1301 | static analysis | ✔ promoted |
| SAV-1321 | mixed | ✔ promoted |
| SAV-1322 | static analysis | ✔ promoted |
| SAV-1323 | static analysis | ✔ promoted (amended) |
| SAV-1324 | static analysis | ✔ promoted (amended) |
| SAV-1329 | static analysis | ✔ promoted (amended) |
| SAV-1330 | static analysis | ✔ promoted |
| SAV-1331 | static analysis | ✔ promoted (partially retracted) |
| SAV-1332 | static analysis | ✔ promoted (amended) |
| SAV-1333 | static analysis | ✔ promoted |
| SAV-1334 | static analysis | ✔ promoted |
| SAV-1335 | static analysis | ✔ promoted |
| SAV-1336 | static analysis | ✔ promoted |
| SAV-1337 | static analysis | ✔ promoted (amended) |
| SAV-1338 | static analysis | ✔ promoted (amended) |
| SAV-1339 | static analysis | ✔ promoted (amended) |
| SAV-1340 | mixed | ✔ promoted |
| SAV-1341 | mixed | ✔ promoted |
| SAV-1345 | static analysis | ✔ promoted |
| SAV-1346 | static analysis | ✔ promoted |
| SAV-1347 | static analysis | ✔ promoted (amended) |
| SAV-1348 | static analysis | ✔ promoted |
| SAV-1353 | static analysis | ✔ promoted (amended) |
| SAV-1354 | static analysis | ✔ promoted |
| SAV-1355 | static analysis | ✔ promoted (amended) |
| SAV-1356 | static analysis | ✔ promoted |
| SAV-1357 | static analysis | ✔ promoted |
| SAV-1358 | static analysis | ✔ promoted |
| SAV-1359 | static analysis | ✔ promoted (amended) |
| SAV-1360 | static analysis | ✔ promoted (amended) |
| SAV-1361 | mixed | ✔ promoted (branch candidate) |
| SAV-1364 | mixed | ✔ promoted (branch candidate) |
| SAV-1365 | static analysis | ✔ promoted (branch candidate, amended) |
| SAV-1366 | static analysis | ✔ promoted (branch candidate, amended) |
| SAV-1368 | static analysis | ✔ promoted |
| SAV-1369 | static analysis | ✔ promoted |
| SAV-1370 | static analysis | ✔ promoted |
| SAV-1371 | static analysis | ✔ promoted |
| SAV-1372 | mixed | ✔ promoted |
| SAV-1373 | static analysis | ✔ promoted (amended) |
| SAV-1374 | mixed | ✔ promoted |
| SAV-1376 | static analysis | ✔ promoted |
| SAV-1377 | mixed | ✔ promoted |
| SAV-1378 | static analysis | ✔ promoted |
| SAV-1379 | static analysis | ✔ promoted |
| SAV-1380 | static analysis | ✔ promoted |
| SAV-1381 | static analysis | ✔ promoted |
| SAV-1385 | static analysis | ● active |
| SAV-1386 | static analysis | ● active |
| SAV-1387 | static analysis | ● active |
| SAV-1388 | static analysis | ● active (amended) |
| SAV-1390 | static analysis | ✔ promoted (branch candidate) |
| SAV-1391 | static analysis | ✔ promoted (branch candidate) |
| SAV-1392 | static analysis | ✔ promoted (branch candidate, amended) |
| SAV-1393 | static analysis | ✔ promoted (branch candidate) |
| SAV-1395 | mixed | ✔ promoted (branch candidate) |
| SAV-1396 | static analysis | ✔ promoted (branch candidate) |
| SAV-1397 | static analysis | ✔ promoted (branch candidate) |
| SAV-1398 | static analysis | ✔ promoted (branch candidate) |
| SAV-1406 | static analysis | ✔ promoted (branch candidate) |
| SAV-1421 | static analysis | ● active |
| SAV-1427 | static analysis | ● active (amended) |
| SAV-1428 | static analysis | ● active (amended) |
| SAV-1429 | static analysis | ● active |
| SAV-1430 | static analysis | ● active (amended) |
| SAV-1431 | static analysis | ● active |
| SAV-1409 | static analysis | ● active (amended) |
| SAV-1410 | static analysis | ● active (amended) |
| SAV-1411 | static analysis | ● active |
| SAV-1437 | static analysis | ● active |
| SAV-1438 | static analysis | ● active |
| SAV-1439 | static analysis | ● active (amended) |
| SAV-1440 | static analysis | ● active |
| SAV-1465 | static analysis | ● active (amended) |
| SAV-1470 | static analysis | ● active (amended) |
| SAV-1471 | static analysis | ● active (amended) |
| SAV-1472 | static analysis | ● active |
| SAV-1473 | static analysis | ● active (amended) |
| SAV-1474 | static analysis | ● active |
| SAV-1457 | static analysis | ● active |
| SAV-1458 | static analysis | ● active (amended, partially retracted) |
| SAV-1459 | static analysis | ● active |
| SAV-1545 | static analysis | ✔ promoted (amended) |
| SAV-1546 | static analysis | ✔ promoted |
| SAV-1590 | static analysis | ● active (amended) |
| SAV-1575 | static analysis | ● active (amended) |
| SAV-1638 | static analysis | ● active (branch candidate) |
| SAV-1576 | static analysis | ● active |
| SAV-1577 | static analysis | ● active (amended) |
| SAV-1628 | static analysis | ● active (branch candidate, amended) |
| SAV-1642 | static analysis | ● active |
| SAV-1643 | static analysis | ● active |
| SAV-1644 | static analysis | ● active |
| SAV-1485 | static analysis | ● active (amended) |
| SAV-1486 | static analysis | ● active (amended) |
| SAV-1487 | static analysis | ● active |
| SAV-1663 | static analysis | ● active |
| SAV-1669 | static analysis | ● active |
| SAV-1675 | static analysis | ● active |
| SAV-1691 | static analysis | ● active |
| SAV-1679 | static analysis | ● active |
| SAV-1680 | static analysis | ● active |
| SAV-1695 | static analysis | ● active |
| SAV-1705 | static analysis | ● active |
| SAV-1715 | static analysis | ● active (amended) |
| SAV-1716 | static analysis | ● active (amended) |
| SAV-1717 | static analysis | ● active |
| SAV-1718 | static analysis | ● active |
| SAV-1807 | static analysis | ✔ promoted (amended) |
| SAV-1808 | static analysis | ✔ promoted |
| SAV-1809 | static analysis | ✔ promoted (amended) |
| SAV-1810 | static analysis | ✔ promoted |
| SAV-1811 | static analysis | ✔ promoted |
| SAV-1812 | static analysis | ✔ promoted (amended) |
| SAV-1813 | static analysis | ✔ promoted (amended) |
| SAV-1795 | static analysis | ✔ promoted |
| SAV-1796 | static analysis | ✔ promoted |
| SAV-1797 | static analysis | ✔ promoted (amended) |
| SAV-1798 | static analysis | ✔ promoted |
| SAV-1799 | static analysis | ✔ promoted |
| SAV-1783 | static analysis | ● active |
| SAV-1784 | static analysis | ● active |
| SAV-1785 | static analysis | ● active |
| SAV-1786 | static analysis | ● active |
| SAV-1787 | static analysis | ● active (amended) |
| SAV-1788 | static analysis | ● active |
| SAV-1789 | static analysis | ● active (amended) |
| SAV-1755 | mixed | ● active |
| SAV-1756 | static analysis | ● active |
| SAV-1757 | static analysis | ● active |
| SAV-1758 | static analysis | ● active |
| SAV-1759 | static analysis | ● active |
| SAV-1760 | static analysis | ● active |
| SAV-1761 | static analysis | ● active |
| SAV-1819 | static analysis | ✔ promoted (amended) |
| SAV-1820 | static analysis | ✔ promoted |
| SAV-1821 | static analysis | ✔ promoted |
| SAV-1822 | static analysis | ✔ promoted (amended) |
| SAV-1823 | static analysis | ✔ promoted (amended) |
| SAV-1824 | static analysis | ✔ promoted |
| SAV-1825 | static analysis | ✔ promoted (amended) |
| SAV-1843 | static analysis | ● active (amended) |
| SAV-1844 | static analysis | ● active |
| SAV-1845 | static analysis | ● active |
| SAV-1846 | static analysis | ● active (amended) |
| SAV-1847 | static analysis | ● active |
| SAV-1848 | static analysis | ● active |
| SAV-1771 | static analysis | ● active (amended) |
| SAV-1772 | static analysis | ● active |
| SAV-1773 | static analysis | ● active |
| SAV-1774 | static analysis | ● active |
| SAV-1775 | static analysis | ● active |
| SAV-1776 | static analysis | ● active |
| SAV-1777 | static analysis | ● active |
| SAV-1831 | static analysis | ● active |
| SAV-1832 | static analysis | ● active |
| SAV-1833 | mixed | ● active |
| SAV-1834 | static analysis | ● active |
| SAV-1835 | static analysis | ● active |
| SAV-1836 | static analysis | ● active |
| SAV-1837 | static analysis | ● active |
| SAV-1838 | static analysis | ● active |
| SAV-1879 | static analysis | ✔ promoted |
| SAV-1880 | mixed | ✔ promoted |
| SAV-1881 | static analysis | ✔ promoted (amended) |
| SAV-1882 | static analysis | ✔ promoted |
| SAV-1883 | mixed | ✔ promoted |
| SAV-1884 | static analysis | ✔ promoted (amended) |
| SAV-1855 | static analysis | ● active |
| SAV-1856 | static analysis | ● active |
| SAV-1857 | static analysis | ● active (amended) |
| SAV-1858 | static analysis | ● active |
| SAV-1859 | static analysis | ● active (amended) |
| SAV-1860 | static analysis | ● active |
| SAV-1867 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-1868 | static analysis | ✔ promoted |
| SAV-1869 | static analysis | ✔ promoted |
| SAV-1903 | static analysis | ✔ promoted |
| SAV-1951 | static analysis | ✔ promoted |
| SAV-1952 | static analysis | ✔ promoted |
| SAV-1953 | static analysis | ✔ promoted |
| SAV-1954 | static analysis | ✔ promoted (amended, partially retracted) |
| SAV-1955 | static analysis | ✔ promoted |
| SAV-1939 | static analysis | ✔ promoted |
| SAV-1940 | mixed | ✔ promoted |
| SAV-1963 | mixed | ✔ promoted |
| SAV-1975 | static analysis | ✔ promoted (amended) |
| SAV-1981 | mixed | ● active (amended) |
| SAV-1982 | mixed | ● active (amended) |
| SAV-1989 | static analysis | ● active (branch candidate) |
| SAV-1990 | static analysis | ● active (branch candidate, amended, partially retracted) |
| SAV-1991 | static analysis | ● active (branch candidate) |
| SAV-1968 | static analysis | ✔ promoted |
| SAV-2005 | mixed | ● active (branch candidate) |
| SAV-2006 | static analysis | ● active (amended, branch candidate) |
| SAV-2007 | static analysis | ● active (branch candidate) |
| SAV-2011 | static analysis | ● active (branch candidate) |
| SAV-2012 | static analysis | ● active (branch candidate) |
| SAV-2013 | static analysis | ● active (branch candidate) |
| SAV-2017 | static analysis | ● active (branch candidate) |
| SAV-2033 | static analysis | ● active (amended, branch candidate) |
| SAV-2028 | static analysis | ● active (branch candidate) |
| SAV-2043 | static analysis | ● active (branch candidate) |
| SAV-2053 | static analysis | ● active (branch candidate) |
| SAV-2054 | static analysis | ● active (branch candidate) |
| SAV-2073 | static analysis | ● active (branch candidate) |
| SAV-2074 | static analysis | ● active (branch candidate) |
| SAV-2088 | static analysis | ● active (branch candidate) |
| SAV-2098 | static analysis | ● active (amended, branch candidate) |
| SAV-2118 | static analysis | ● active (branch candidate) |
| SAV-2113 | static analysis | ● active (branch candidate) |
| SAV-2128 | static analysis | ● active (branch candidate) |
| SAV-2129 | static analysis | ● active (branch candidate) |
| SAV-2123 | static analysis | ● active |
| SAV-2148 | static analysis | ✔ promoted |
| SAV-2178 | static analysis | ● active (amended) |
| SAV-2198 | static analysis | ✔ promoted |
| SAV-2201 | static analysis | ✔ promoted |
| SAV-2202 | static analysis | ✔ promoted |
| SAV-2203 | static analysis | ✔ promoted |
| SAV-2207 | mixed | ● active |
| SAV-2219 | mixed | ● active (branch candidate, amended) |
| SAV-2221 | static analysis | ● active (branch candidate) |
| SAV-2223 | static analysis | ● active (branch candidate) |
| SAV-2225 | mixed | ✔ promoted |
| SAV-2226 | static analysis | ✔ promoted |
| SAV-2233 | mixed | ✔ promoted |
| SAV-2234 | static analysis | ✔ promoted |
| SAV-2238 | static analysis | ✔ promoted |

## Ledger session

| ID | Method | Status |
|---|---|---|
| SESS-DEFEAT-064 | static analysis | ● active |
| SESS-DEFEAT-065 | static analysis | ● active |
| SESS-INPUT-037 | static analysis | ● active (partially retracted) |
| SESS-OBJ-001 | static analysis | ● active |
| SESS-PHASE-002 | static analysis | ● active (partially retracted) |
| SESS-SCREEN-003 | static analysis | ● active |
| SESS-TICK-004 | static analysis | ● active |
| SESS-CLOCK-005 | static analysis | ● active |
| SESS-TICK-006 | static analysis | ● active |
| SESS-IDLE-007 | static analysis | ● active |
| SESS-CMD-008 | static analysis | ● active (amended) |
| SESS-LOAD-009 | static analysis | ● active |
| SESS-MAP-010 | static analysis | ● active (partially retracted, amended, superseded) |
| SESS-END-011 | static analysis | ● active (amended, superseded) |
| SESS-LOSE-012 | static analysis | ● active |
| SESS-HERO-013 | static analysis | ● active |
| SESS-HERO-014 | static analysis | ● active (amended, superseded) |
| SESS-CMD-015 | static analysis | ● active |
| SESS-CMD-016 | static analysis | ● active |
| SESS-PARAM-017 | static analysis | ● active (partially retracted) |
| SESS-PACE-018 | static analysis | ● active (amended) |
| SESS-IDLE-019 | static analysis | ● active |
| SESS-PAUSE-020 | static analysis | ● active |
| SESS-CLOCK-021 | static analysis | ● active |
| SESS-TIMER-022 | static analysis | ● active |
| SESS-STATE-023 | static analysis | ● active |
| SESS-DIPLO-024 | static analysis | ● active (amended) |
| SESS-DIPLO-025 | static analysis | ● active (amended) |
| SESS-TICK-026 | static analysis | ● active |
| SESS-TICK-027 | static analysis | ● active |
| SESS-VIEW-028 | static analysis | ● active (amended) |
| SESS-VIEW-029 | static analysis | ● active |
| SESS-VIEW-030 | static analysis | ● active |
| SESS-VIEW-031 | static analysis | ● active (amended) |
| SESS-DEFNAME-032 | static analysis | ● active |
| SESS-NAMEGATE-033 | static analysis | ● active (amended) |
| SESS-START-034 | static analysis | ✔ promoted (amended) |
| SESS-PLAYER-035 | static analysis | ● active |
| SESS-START-036 | static analysis | ● active |
| SESS-COMPOSE-056 | static analysis | ● active |
| SESS-COMPOSE-057 | static analysis | ● active |
| SESS-COMPOSE-058 | static analysis | ● active |
| SESS-COMPOSE-059 | static analysis | ● active |
| SESS-COMPOSE-060 | static analysis | ● active |
| SESS-072 | static analysis | ✔ promoted |
| SESS-073 | static analysis | ✔ promoted |
| SESS-074 | static analysis | ✔ promoted |
| SESS-075 | static analysis | ✔ promoted |
| SESS-082 | static analysis | ✔ promoted |
| SESS-083 | static analysis | ✔ promoted |
| SESS-084 | static analysis | ✔ promoted |
| SESS-085 | static analysis | ✔ promoted |
| SESS-086 | static analysis | ✔ promoted |
| SESS-087 | static analysis | ✔ promoted |
| SESS-088 | static analysis | ✔ promoted |
| SESS-090 | static analysis | ✔ promoted |
| SESS-091 | static analysis | ✔ promoted |
| SESS-100 | static analysis | ● active (branch candidate, amended) |
| SESS-101 | static analysis | ● active (branch candidate) |
| SESS-102 | static analysis | ● active (branch candidate, amended) |
| SESSION-121 | static analysis | ● active (branch candidate) |
| SESSION-122 | static analysis | ● active (branch candidate) |
| SESSION-123 | static analysis | ● active (branch candidate) |
| SESSION-124 | static analysis | ● active (partially retracted, amended, branch candidate) |
| SESSION-125 | static analysis | ● active (branch candidate) |
| SESSION-126 | static analysis | ● active (amended) |
| SESSION-149 | static analysis | ● active (amended) |
| SESS-247 | static analysis | ✔ promoted |
| SESS-248 | static analysis | ✔ promoted |
| SESS-249 | static analysis | ✔ promoted |
| SESS-235 | static analysis | ✔ promoted |
| SESS-236 | static analysis | ✔ promoted |
| SESS-237 | static analysis | ✔ promoted (amended) |
| SESS-238 | static analysis | ✔ promoted |
| SESS-239 | static analysis | ✔ promoted |
| SESSION-223 | static analysis | ● active |
| SESS-199 | static analysis | ● active |
| SESS-259 | static analysis | ✔ promoted (amended) |
| SESS-260 | static analysis | ✔ promoted (amended) |
| SESS-261 | static analysis | ✔ promoted |
| SESS-283 | static analysis | ● active |
| SESS-284 | static analysis | ● active |
| SESSION-211 | static analysis | ● active (amended) |
| SESSION-212 | static analysis | ● active |
| SESSION-213 | static analysis | ● active (amended) |
| SESS-271 | static analysis | ● active |
| SESS-272 | static analysis | ● active |
| SESS-273 | static analysis | ● active |
| SESS-307 | static analysis | ✔ promoted (amended) |
| SESS-308 | static analysis | ✔ promoted (amended) |
| SESS-309 | mixed | ✔ promoted |
| SESS-310 | mixed | ✔ promoted |
| SESS-295 | static analysis | ● active |
| SESS-296 | static analysis | ● active |
| SESS-311 | static analysis | ✔ promoted (amended) |
| SESS-319 | static analysis | ✔ promoted |
| SESS-337 | static analysis | ✔ promoted (amended) |
| SESS-338 | static analysis | ✔ promoted |
| SESS-339 | static analysis | ✔ promoted |
| SESS-340 | static analysis | ✔ promoted |
| SESS-341 | static analysis | ✔ promoted (amended) |
| SESS-342 | static analysis | ✔ promoted |
| SESS-349 | static analysis | ✔ promoted |
| SESS-331 | static analysis | ● active |
| SESS-332 | static analysis | ● active |
| SESS-333 | static analysis | ● active |
| SESSION-363 | static analysis | ● active (branch candidate) |
| SESSION-364 | static analysis | ● active (branch candidate) |
| SESSION-369 | static analysis | ✔ promoted (amended, branch candidate) |
| SESSION-370 | static analysis | ✔ promoted (branch candidate) |
| SESSION-379 | static analysis | ● active (branch candidate, amended) |
| SESSION-380 | static analysis | ● active (branch candidate) |
| SESSION-381 | static analysis | ● active (branch candidate) |
| SESSION-373 | static analysis | ● active (branch candidate) |
| SESSION-374 | static analysis | ● active (branch candidate) |
| SESSION-375 | static analysis | ● active (branch candidate) |
| SESSION-376 | static analysis | ● active (branch candidate) |
| SESSION-377 | static analysis | ● active (branch candidate, amended) |
| SESSION-378 | static analysis | ● active (branch candidate) |
| SESSION-385 | static analysis | ● active (branch candidate, amended) |
| SESSION-386 | static analysis | ● active (amended, branch candidate) |
| SESSION-387 | static analysis | ● active (branch candidate) |
| SESSION-388 | static analysis | ● active (branch candidate) |
| SESSION-391 | static analysis | ● active (branch candidate) |
| SESSION-392 | static analysis | ● active (amended, branch candidate) |
| SESSION-410 | static analysis | ● active (branch candidate) |
| SESSION-411 | static analysis | ● active (amended, branch candidate) |
| SESSION-400 | static analysis | ● active (amended, branch candidate) |
| SESSION-401 | static analysis | ● active (amended, branch candidate) |
| SESSION-405 | static analysis | ● active (branch candidate) |
| SESSION-406 | static analysis | ● active (branch candidate) |
| SESSION-407 | static analysis | ● active (amended, branch candidate) |
| SESSION-408 | static analysis | ● active (branch candidate, amended) |
| SESSION-420 | static analysis | ● active (branch candidate, amended) |
| SESSION-415 | static analysis | ● active (amended, branch candidate) |
| SESSION-425 | static analysis | ● active (branch candidate, amended) |
| SESSION-426 | static analysis | ● active (branch candidate) |
| SESSION-435 | static analysis | ● active (amended, branch candidate) |
| SESSION-436 | static analysis | ● active (amended, branch candidate) |
| SESSION-437 | static analysis | ● active (branch candidate) |
| SESSION-430 | static analysis | ● active (amended, branch candidate) |
| SESSION-431 | static analysis | ● active (branch candidate) |
| SESSION-432 | static analysis | ● active (branch candidate, amended) |
| SESSION-433 | static analysis | ● active (amended, branch candidate) |
| SESSION-445 | static analysis | ● active (branch candidate) |
| SESSION-446 | static analysis | ● active (branch candidate) |
| SESSION-447 | static analysis | ● active (branch candidate) |
| SESSION-448 | static analysis | ● active (branch candidate, amended) |
| SESSION-449 | static analysis | ● active (branch candidate) |
| SESSION-440 | static analysis | ● active (branch candidate) |
| SESSION-441 | static analysis | ● active (branch candidate) |
| SESSION-450 | static analysis | ● active (branch candidate, amended) |
| SESSION-451 | static analysis | ● active (amended, branch candidate) |
| SESSION-455 | static analysis | ● active (branch candidate) |
| SESSION-456 | static analysis | ● active (branch candidate) |
| SESSION-460 | static analysis | ● active (branch candidate) |
| SESSION-465 | static analysis | ● active (branch candidate, amended) |
| SESSION-466 | static analysis | ● active (branch candidate) |
| SESSION-467 | static analysis | ● active (branch candidate) |
| SESSION-470 | static analysis | ● active (amended, branch candidate) |
| SESSION-471 | static analysis | ● active (branch candidate) |
| SESSION-472 | static analysis | ● active (branch candidate) |
| SESSION-480 | static analysis | ● active (branch candidate) |
| SESSION-481 | static analysis | ● active (branch candidate) |
| SESSION-482 | static analysis | ● active (branch candidate) |
| SESSION-475 | static analysis | ● active (branch candidate) |
| SESSION-476 | static analysis | ● active (branch candidate) |
| SESSION-477 | static analysis | ● active (branch candidate) |
| SESSION-485 | static analysis | ● active (branch candidate) |
| SESSION-486 | static analysis | ● active (branch candidate) |
| SESSION-495 | static analysis | ● active (branch candidate) |
| SESSION-496 | static analysis | ● active (branch candidate) |
| SESSION-497 | static analysis | ● active (branch candidate, amended) |
| SESSION-498 | static analysis | ● active (branch candidate) |
| SESSION-499 | static analysis | ● active (branch candidate) |
| SESSION-505 | static analysis | ● active (branch candidate) |
| SESSION-507 | static analysis | ● active (branch candidate) |
| SESSION-508 | static analysis | ● active (branch candidate) |
| SESSION-509 | static analysis | ● active (branch candidate) |
| SESSION-490 | static analysis | ● active (branch candidate) |
| SESSION-491 | static analysis | ● active (branch candidate, amended) |
| SESSION-492 | static analysis | ● active (branch candidate) |
| SESSION-493 | static analysis | ● active (branch candidate) |
| SESSION-494 | static analysis | ● active (amended, branch candidate) |
| SESSION-501 | static analysis | ● active |
| SESSION-502 | static analysis | ● active |
| SESSION-503 | static analysis | ● active |
| SESSION-504 | static analysis | ● active |
| SESS-551 | static analysis | ● active (branch candidate) |
| SESS-556 | static analysis | ● active (branch candidate) |
| SESS-572 | static analysis | ✔ promoted (branch candidate) |

## Ledger shop

| ID | Method | Status |
|---|---|---|
| SHOP-ANIMATION-081 | static analysis | ✔ promoted |
| SHOP-ANIMATION-082 | static analysis | ✔ promoted |
| SHOP-ANIMATION-083 | static analysis | ✔ promoted |
| SHOP-ANIMATION-084 | static analysis | ✔ promoted |
| SHOP-ANIMATION-085 | static analysis | ✔ promoted |
| SHOP-CONSUME-073 | static analysis | ✔ promoted |
| SHOP-CONSUME-074 | static analysis | ✔ promoted |
| SHOP-CLS-001 | static analysis | ● active |
| SHOP-OBJ-002 | static analysis | ● active (superseded, partially retracted) |
| SHOP-ENTRY-003 | static analysis | ● active (amended) |
| SHOP-CAP-004 | static analysis | ● active |
| SHOP-GEN-005 | static analysis | ● active (partially retracted) |
| SHOP-POOL-006 | static analysis | ● active (partially retracted) |
| SHOP-MAGIC-007 | static analysis | ● active (amended, partially retracted) |
| SHOP-RNG-008 | static analysis | ● active (amended) |
| SHOP-BUY-009 | static analysis | ● active (amended) |
| SHOP-SELL-010 | static analysis | ● active (amended) |
| SHOP-PRICE-011 | static analysis | ● active (amended) |
| SHOP-LIFE-013 | static analysis | ● active (amended) |
| SHOP-LIFE-014 | static analysis | ● active (amended) |
| SHOP-SAVE-015 | static analysis | ● active |
| SHOP-ENTRY-016 | static analysis | ● active (amended, contested, partially retracted) |
| SHOP-ROUND-017 | static analysis | ● active (partially retracted) |
| SHOP-NPC-012 | static analysis | ● active (amended, superseded) |
| SHOP-MISSION-018 | static analysis | ● active |
| SHOP-MISSION-019 | static analysis | ● active |
| SHOP-MISSION-020 | mixed | ● active (amended, partially retracted) |
| SHOP-POOL-021 | static analysis | ✔ promoted (amended, partially retracted) |
| SHOP-TOWN-022 | static analysis | ● active |
| SHOP-TOWN-023 | static analysis | ● active |
| SHOP-TRAY-024 | static analysis | ● active |
| SHOP-TRAY-025 | static analysis | ● active (amended, partially retracted) |
| SHOP-TRAY-026 | static analysis | ● active |
| SHOP-TRAY-027 | static analysis | ● active |
| SHOP-DUP-028 | static analysis | ● active (amended, partially retracted) |
| SHOP-DOC-029 | mixed | ✔ promoted |
| SHOP-SCREEN-030 | static analysis | ● active (amended) |
| SHOP-SCREEN-031 | static analysis | ● active |
| SHOP-SCREEN-032 | static analysis | ● active |
| SHOP-SCREEN-033 | static analysis | ● active |
| SHOP-SCREEN-034 | static analysis | ● active (partially retracted) |
| SHOP-SCREEN-035 | static analysis | ● active (amended) |
| SHOP-SCREEN-036 | static analysis | ● active (amended) |
| SHOP-SCREEN-037 | static analysis | ● active |
| SHOP-SCREEN-038 | static analysis | ● active |
| SHOP-SCREEN-039 | static analysis | ● active (amended) |
| SHOP-USABLE-040 | static analysis | ● active |
| SHOP-FIGURE-041 | static analysis | ● active |
| SHOP-FIGURE-042 | static analysis | ● active |
| SHOP-PICKER-043 | static analysis | ● active (amended, partially retracted) |
| SHOP-VIEW-044 | static analysis | ● active |
| SHOP-TIP-045 | static analysis | ● active |
| SHOP-MERCHANT-046 | static analysis | ● active |
| SHOP-SHELF-047 | static analysis | ● active |
| SHOP-MONEY-048 | static analysis | ● active |
| SHOP-LIMIT-049 | mixed | ● active |
| SHOP-050 | static analysis | ● active |
| SHOP-051 | static analysis | ● active |
| SHOP-052 | static analysis | ● active |
| SHOP-EFFPOOL-061 | mixed | ● active |
| SHOP-EFFWEIGHT-062 | mixed | ● active |
| SHOP-EFFPAY-063 | mixed | ● active |
| SHOP-EFFRANGE-064 | mixed | ● active |
| SHOP-EFFCAST-065 | mixed | ● active |
| SHOP-EFFPRICE-066 | mixed | ● active (partially retracted) |
| SHOP-EFFORDER-067 | mixed | ● active (amended) |
| SHOP-EFFRETRY-068 | mixed | ● active |
| SHOP-EFFCAP-069 | mixed | ● active |
| SHOP-EFFBASE-070 | mixed | ● active |
| SHOP-EFFALT-071 | static analysis | ● active |
| SHOP-EFFSEED-072 | mixed | ● active |
| SHOP-102 | static analysis | ✔ promoted |
| SHOP-103 | static analysis | ✔ promoted |
| SHOP-104 | static analysis | ✔ promoted |
| SHOP-105 | static analysis | ✔ promoted |
| SHOP-096 | static analysis | ● active |
| SHOP-097 | static analysis | ● active (amended) |
| SHOP-098 | static analysis | ● active (partially retracted) |
| SHOP-099 | static analysis | ● active (amended) |
| SHOP-100 | static analysis | ● active |
| SHOP-101 | static analysis | ● active |
| SHOP-114 | static analysis | ● active (branch candidate) |
| SHOP-115 | static analysis | ● active (amended) |
| SHOP-116 | static analysis | ● active (partially retracted) |
| SHOP-106 | static analysis | ● active (branch candidate) |
| SHOP-107 | static analysis | ● active (branch candidate, amended, partially retracted) |
| SHOP-108 | static analysis | ● active (branch candidate) |
| SHOP-109 | static analysis | ● active (partially retracted) |
| SHOP-110 | static analysis | ● active (branch candidate) |
| SHOP-111 | static analysis | ● active (branch candidate) |
| SHOP-112 | static analysis | ● active (branch candidate) |
| SHOP-118 | static analysis | ✔ promoted (amended) |
| SHOP-119 | static analysis | ✔ promoted |
| SHOP-120 | static analysis | ✔ promoted |
| SHOP-121 | static analysis | ✔ promoted |
| SHOP-124 | static analysis | ● active |
| SHOP-125 | static analysis | ● active (amended) |
| SHOP-126 | static analysis | ● active (amended) |
| SHOP-128 | static analysis | ● active (branch candidate) |
| SHOP-129 | static analysis | ● active (branch candidate) |
| SHOP-130 | static analysis | ● active (branch candidate, amended) |
| SHOP-SOUND-134 | static analysis | ● active (branch candidate) |
| SHOP-SOUND-135 | static analysis | ● active (branch candidate) |
| SHOP-SOUND-136 | static analysis | ● active (branch candidate) |
| SHOP-SOUND-137 | static analysis | ● active (branch candidate) |
| SHOP-SOUND-138 | static analysis | ● active (branch candidate) |
| SHOP-SOUND-139 | static analysis | ● active (branch candidate) |
| SHOP-142 | static analysis | ✔ promoted (branch candidate) |
| SHOP-143 | static analysis | ✔ promoted (branch candidate) |
| SHOP-144 | static analysis | ● active |
| SHOP-145 | static analysis | ● active |
| SHOP-146 | static analysis | ● active |
| SHOP-147 | mixed | ● active |
| SHOP-148 | static analysis | ● active |
| SHOP-ROUTE-150 | mixed | ● active |
| SHOP-ROUTE-151 | mixed | ● active |
| SHOP-ROUTE-152 | mixed | ● active (amended) |
| SHOP-156 | static analysis | ✔ promoted (branch candidate) |
| SHOP-157 | static analysis | ✔ promoted (branch candidate) |
| SHOP-158 | static analysis | ● active |
| SHOP-154 | static analysis | ● active (amended, branch candidate) |
| SHOP-155 | static analysis | ● active (branch candidate, amended) |
| SHOP-178 | static analysis | ● active (amended) |
| SHOP-179 | static analysis | ● active (amended, partially retracted) |
| SHOP-180 | static analysis | ● active (amended) |
| SHOP-161 | static analysis | ● active |
| SHOP-162 | static analysis | ● active (amended) |
| SHOP-163 | static analysis | ● active |
| SHOP-164 | static analysis | ● active |
| SHOP-173 | static analysis | ● active |
| SHOP-194 | static analysis | ● active (branch candidate, amended, partially retracted) |
| SHOP-195 | static analysis | ● active (branch candidate, amended) |
| SHOP-198 | static analysis | ● active |
| SHOP-236 | static analysis | ✔ promoted |
| SHOP-212 | static analysis | ● active (amended) |
| SHOP-213 | static analysis | ● active (amended) |
| SHOP-214 | static analysis | ● active (amended) |
| SHOP-215 | static analysis | ● active |
| SHOP-200 | static analysis | ● active |
| SHOP-201 | static analysis | ● active |
| SHOP-202 | static analysis | ● active |
| SHOP-203 | static analysis | ● active |
| SHOP-204 | static analysis | ● active (amended, partially retracted) |
| SHOP-224 | static analysis | ✔ promoted |
| SHOP-225 | static analysis | ✔ promoted |
| SHOP-226 | static analysis | ✔ promoted (amended, partially retracted) |
| SHOP-227 | static analysis | ✔ promoted |
| SHOP-228 | static analysis | ✔ promoted (amended) |
| SHOP-229 | static analysis | ✔ promoted |
| SHOP-230 | static analysis | ✔ promoted (amended) |
| SHOP-248 | static analysis | ● active |
| SHOP-249 | static analysis | ● active |
| SHOP-250 | static analysis | ● active (amended, partially retracted) |
| SHOP-272 | mixed | ✔ promoted |
| SHOP-273 | mixed | ✔ promoted |
| SHOP-274 | static analysis | ✔ promoted |
| SHOP-275 | static analysis | ✔ promoted |
| SHOP-260 | static analysis | ✔ promoted |
| SHOP-261 | static analysis | ✔ promoted |
| SHOP-262 | static analysis | ✔ promoted |
| SHOP-263 | static analysis | ✔ promoted |
| SHOP-264 | static analysis | ✔ promoted |
| SHOP-296 | static analysis | ✔ promoted |
| SHOP-308 | static analysis | ✔ promoted |
| SHOP-309 | static analysis | ✔ promoted |
| SHOP-320 | static analysis | ✔ promoted |
| SHOP-321 | static analysis | ✔ promoted |
| SHOP-322 | static analysis | ✔ promoted |
| SHOP-344 | static analysis | ✔ promoted |
| SHOP-345 | static analysis | ✔ promoted (amended) |
| SHOP-346 | static analysis | ✔ promoted |
| SHOP-356 | static analysis | ● active |
| SHOP-357 | static analysis | ● active |
| SHOP-358 | static analysis | ● active |
| SHOP-364 | static analysis | ● active (branch candidate, amended) |
| SHOP-376 | static analysis | ● active (branch candidate, amended) |
| SHOP-377 | static analysis | ● active (amended, branch candidate) |
| SHOP-392 | static analysis | ● active (amended, branch candidate) |
| SHOP-387 | static analysis | ● active (branch candidate) |
| SHOP-402 | static analysis | ● active (branch candidate) |
| SHOP-403 | static analysis | ● active (branch candidate) |
| SHOP-407 | static analysis | ● active (branch candidate) |
| SHOP-408 | static analysis | ● active (branch candidate) |
| SHOP-412 | static analysis | ● active (branch candidate) |
| SHOP-422 | static analysis | ● active (branch candidate) |
| SHOP-423 | static analysis | ● active (branch candidate) |
| SHOP-432 | static analysis | ● active (amended, branch candidate) |
| SHOP-442 | static analysis | ● active (branch candidate) |
| SHOP-443 | static analysis | ● active (branch candidate) |
| SHOP-444 | static analysis | ● active (branch candidate) |
| SHOP-452 | static analysis | ● active (branch candidate) |
| SHOP-462 | static analysis | ● active (branch candidate) |
| SHOP-463 | static analysis | ● active (branch candidate) |
| SHOP-464 | static analysis | ● active (branch candidate) |
| SHOP-467 | static analysis | ● active (branch candidate) |
| SHOP-468 | static analysis | ● active (branch candidate) |
| SHOP-517 | static analysis | ✔ promoted |
| SHOP-522 | static analysis | ● active (branch candidate) |
| SHOP-524 | static analysis | ✔ promoted (branch candidate) |
| SHOP-525 | static analysis | ✔ promoted (branch candidate, amended) |
| SHOP-546 | static analysis | ✔ promoted (branch candidate) |
| SHOP-547 | static analysis | ✔ promoted (branch candidate) |

## Ledger spr16a

| ID | Method | Status |
|---|---|---|
| SPR16A-CURSOR-046 | mixed | ● active |
| SPR16A-STRUCT-001 | mixed | ● active (amended) |
| SPR16A-RLE-002 | static analysis | ● active (amended by EXP-0356) |
| SPR16A-RLE-003 | mixed | ● active |
| SPR16A-PIX-004 | mixed | ✖ retracted |
| SPR16A-PIX-005 | mixed | ✖ retracted |
| SPR16A-PAL-006 | mixed | ✖ retracted |
| SPR16A-PAL-008 | static analysis | ● active |
| SPR16A-PIX-009 | mixed | ✖ retracted |
| SPR16A-PIX-010 | mixed | ✖ retracted |
| SPR16A-PIX-011 | static analysis | ● active (amended by EXP-0356) |
| SPR16A-FONT-007 | mixed | ● active (amended) |
| SPR16A-TRLR-012 | static analysis | ● active (amended; .16 clauses partially retracted) |
| SPR16A-FONT-013 | static analysis | ● active |
| SPR16A-FONT-014 | static analysis | ● active (partially retracted) |
| SPR16A-FONT-015 | static analysis | ● active |
| SPR16A-RDR-017 | static analysis | ● active (partially retracted) |
| SPR16A-FONT-018 | static analysis | ● active (amended) |
| SPR16A-FONT-019 | static analysis | ● active |
| SPR16A-FONT-020 | static analysis | ● active (amended) |
| SPR16A-FONT-021 | mixed | ● active |
| SPR16A-FONT-022 | mixed | ● active (amended) |
| SPR16A-TXT-023 | static analysis |  |
| SPR16A-BOUND-016 | mixed | ● active |
| SPR16A-PROJ-024 | mixed | ● active |
| SPR16A-ALPHA-025 | static analysis |  |
| SPR16A-PROJ-026 | mixed | ● active |
| SPR16A-ICON-027 | mixed | ● active |
| SPR16A-CAST-028 | mixed | ● active |
| SPR16A-MARK-029 | mixed |  |
| SPR16A-PART-030 | static analysis | ✔ promoted |
| SPR16A-031 | mixed | ✔ promoted |
| SPR16A-CURSOR-061 | static analysis | ● active |
| SPR16A-CURSOR-067 | static analysis | ● active |
| SPR16A-070 | static analysis | ✔ promoted |
| SPR16A-071 | static analysis | ✔ promoted |
| SPR16A-072 | static analysis | ✔ promoted |
| SPR16A-073 | static analysis | ✔ promoted |
| SPR16A-078 | static analysis | ✔ promoted |
| SPR16A-079 | static analysis | ✔ promoted |
| SPR16A-080 | mixed | ✔ promoted |
| SPR16A-081 | static analysis | ✔ promoted |
| SPR16A-082 | static analysis | ✔ promoted |
| SPR16A-083 | mixed | ✔ promoted |
| SPR16A-FONT-094 | static analysis | ● active |

## Ledger spr256

| ID | Method | Status |
|---|---|---|
| SPR256-CURSOR-046 | static analysis | ● active |
| SPR256-STRUCT-001 | mixed | ● active |
| SPR256-COUNT-002 | observation | ● active (amended, superseded) |
| SPR256-PAL-003 | observation | ● active |
| SPR256-VAR-004 | observation | ● active |
| SPR256-EXC-005 | observation | ● active (amended) |
| SPR256-CORPUS-006 | observation | ● active (amended) |
| SPR256-RLE-007 | observation | ● active (amended) |
| SPR256-RLE-008 | observation | ● active (amended) |
| SPR256-RLE-009 | observation | ● active (amended) |
| SPR256-RLE-010 | observation | ● active |
| SPR256-PAL-011 | mixed | ● active |
| SPR256-PAL-012 | static analysis | ● active (amended, superseded) |
| SPR256-PAL-013 | mixed | ● active (amended) |
| SPR256-OVL-014 | static analysis | ● active (amended, superseded) |
| SPR256-OVL-015 | mixed | ● active |
| SPR256-TRLR-016 | mixed | ● active (amended) |
| SPR256-EXC-017 | mixed | ● active |
| SPR256-PAL-018 | observation | ● active |
| SPR256-RLE-019 | mixed | ● active |
| SPR256-RLE-020 | static analysis | ● active (amended) |
| SPR256-RLE-022 | mixed | ● active (amended) |
| SPR256-EXC-020 | static analysis | ● active |
| SPR256-TRLR-021 | mixed | ● active |
| SPR256-FRAME-023 | mixed | ● active |
| SPR256-UNIT-024 | static analysis | ● active |
| SPR256-STR-040 | static analysis | ● active |
| SPR256-STR-041 | static analysis | ● active |
| SPR256-EQUIP-042 | mixed | ● active |
| SPR256-PICT-043 | mixed | ● active |
| SPR256-KEY-044 | static analysis | ● active (amended) |
| SPR256-DOLL-045 | static analysis | ● active |
| SPR256-077 | static analysis | ● active |
| SPR256-167 | static analysis | ● active (amended) |
| SPR256-143 | static analysis | ● active |
| SPR256-144 | static analysis | ● active |
| SPR256-061 | static analysis | ✔ promoted |
| SPR256-062 | mixed | ✔ promoted |
| SPR256-063 | static analysis | ✔ promoted |
| SPR256-064 | mixed | ✔ promoted |
| SPR256-065 | mixed | ✔ promoted |
| SPR256-191 | static analysis | ✔ promoted |
| SPR256-203 | static analysis | ✔ promoted |
| SPR256-204 | static analysis | ✔ promoted |
| SPR256-205 | static analysis | ✔ promoted |

## Ledger tavern

| ID | Method | Status |
|---|---|---|
| MERC-TYPE-001 | static analysis | ● active (amended) |
| MERC-SHELF-002 | static analysis | ● active (partially retracted) |
| MERC-HIRE-003 | static analysis | ● active |
| MERC-PRICE-004 | static analysis | ● active (amended) |
| MERC-LEVEL-005 | static analysis | ● active |
| MERC-CMD-007 | static analysis | ● active (amended) |
| MERC-DEATH-006 | static analysis | ● active (amended) |
| MERC-POOL-011 | static analysis | ● active (amended) |
| MERC-POOL-012 | static analysis | ● active |
| TAVERN-MERCVOICE-008 | mixed | ● active (amended) |
| TAVERN-ORDER-015 | static analysis | ● active |
| TAVERN-TALKPIC-016 | static analysis | ● active (amended) |
| TAVERN-TALKSTATS-017 | static analysis | ● active (amended) |
| TAVERN-CLICK-019 | static analysis | ● active (amended) |
| TAVERN-BUTTON-020 | static analysis | ● active (amended) |
| TAVERN-FIGURE-021 | static analysis | ● active |
| TAVERN-LINES-022 | static analysis | ● active |
| TAVERN-023 | static analysis | ✔ promoted |
| TAVERN-024 | static analysis | ✔ promoted |
| TAVERN-027 | static analysis | ● active (branch candidate) |
| TAVERN-028 | static analysis | ● active (branch candidate) |
| TAVERN-ROUTE-031 | mixed | ● active |
| TAVERN-ROUTE-032 | mixed | ● active |
| TAVERN-035 | static analysis | ✔ promoted |
| TAVERN-036 | mixed | ✔ promoted |
| TAVERN-ORDER-038 | static analysis | ● active (amended) |
| TAVERN-STAY-039 | static analysis | ● active |
| TAVERN-LIMIT-040 | static analysis | ● active (amended) |
| TAVERN-ACCEPT-041 | static analysis | ● active |
| TAVERN-BIO-042 | static analysis | ● active |
| TAVERN-UNLOCK-043 | static analysis | ● active (amended) |
| TAVERN-PEOPLE-044 | mixed | ● active |
| TAVERN-ROOTS-045 | mixed | ● active |
| TAVERN-060 | static analysis | ● active |
| TAVERN-077 | static analysis | ● active (amended) |
| TAVERN-078 | static analysis | ● active (amended) |
| TAVERN-065 | static analysis | ● active |
| TAVERN-066 | static analysis | ● active |
| TAVERN-101 | static analysis | ✔ promoted (amended) |
| TAVERN-102 | static analysis | ✔ promoted |
| TAVERN-103 | static analysis | ✔ promoted (amended) |
| TAVERN-104 | static analysis | ✔ promoted |
| TAVERN-105 | static analysis | ✔ promoted |
| TAVERN-106 | static analysis | ✔ promoted |
| TAVERN-113 | static analysis | ● active |
| TAVERN-046 | static analysis | ● active (amended) |
| TAVERN-047 | static analysis | ● active |
| TAVERN-048 | static analysis | ● active (amended) |
| TAVERN-049 | static analysis | ● active |
| TAVERN-089 | static analysis | ✔ promoted |
| TAVERN-090 | static analysis | ✔ promoted |
| TAVERN-125 | static analysis | ✔ promoted |
| TAVERN-149 | mixed | ✔ promoted |
| TAVERN-150 | static analysis | ✔ promoted |
| TAVERN-153 | static analysis | ✔ promoted (branch candidate) |
| TAVERN-166 | static analysis | ● active (branch candidate) |
| TAVERN-196 | static analysis | ● active (branch candidate, amended) |
| TAVERN-197 | static analysis | ● active (branch candidate) |
| TAVERN-241 | static analysis | ● active (branch candidate) |

## Ledger terrain

| ID | Method | Status |
|---|---|---|
| TERR-LOC-001 | mixed | ● active (partially retracted) |
| TERR-LOAD-002 | static analysis | ● active (amended) |
| TERR-IDX-003 | static analysis | ● active (partially retracted) |
| TERR-SEM-004 | static analysis | ● active |
| TERR-VER-005 | mixed | ● active |
| TERR-ANIM-006 | static analysis | ● active |
| TERR-ANIM-007 | static analysis | ● active |
| TERR-ANIM-008 | static analysis | ● active (amended, superseded) |
| TERR-ANIM-009 | static analysis | ● active |
| TERR-ANIM-010 | mixed | ● active |
| TERR-LIGHT-011 | static analysis | ● active (amended, superseded) |
| TERR-LIGHT-012 | static analysis | ● active |
| TERR-LIGHT-013 | static analysis | ● active (amended) |
| TERR-LIGHT-014 | static analysis | ● active (amended, partially retracted) |
| TERR-LIGHT-015 | static analysis | ● active (amended) |
| TERR-LIGHT-016 | mixed | ● active (amended) |
| TERR-DIRT-017 | static analysis | ● active |
| TERR-LIGHT-018 | static analysis | ● active (amended) |
| TERR-LIGHT-019 | static analysis | ● active |
| TERR-LIGHT-020 | mixed | ● active |
| TERR-LIGHT-021 | static analysis | ● active |
| TERR-LIGHT-022 | static analysis | ● active |
| TERR-LIGHT-023 | static analysis | ● active (amended) |
| TERR-EDGE-024 | static analysis | ● active |
| TERR-EDGE-025 | static analysis | ● active |
| TERR-EDGE-026 | static analysis | ● active (partially retracted) |
| TERR-GRID-027 | mixed | ● active |
| TERR-LIGHT-028 | static analysis | ● active |
| TERR-LIGHT-029 | static analysis | ● active |
| TERR-LIGHT-030 | static analysis | ● active (amended, partially retracted) |
| TERR-GEOM-031 | static analysis | ● active (amended) |
| TERR-GEOM-032 | static analysis | ● active |
| TERR-GEOM-033 | static analysis | ● active (amended) |
| TERR-GEOM-034 | static analysis | ● active (amended) |
| TERR-GEOM-035 | static analysis | ● active |
| TERR-GEOM-036 | static analysis | ● active (amended, superseded) |
| TERR-FOG-037 | static analysis | ● active (amended, superseded) |
| TERR-SPR-038 | static analysis | ● active (amended) |
| TERR-SPR-039 | static analysis | ● active (amended) |
| TERR-SPR-040 | static analysis | ● active (amended) |
| TERR-SPR-041 | static analysis | ● active (amended) |
| TERR-SPR-042 | static analysis | ● active (amended, superseded) |
| TERR-SPR-043 | static analysis | ● active |
| TERR-TILE-044 | static analysis | ● active (amended, partially retracted) |
| TERR-SPR-047 | static analysis | ● active (amended) |
| TERR-SPR-048 | static analysis | ● active (partially retracted) |
| TERR-PASS-049 | static analysis | ● active |
| TERR-PASS-050 | static analysis | ● active (partially retracted) |
| TERR-PASS-051 | static analysis | ● active (amended, superseded) |
| TERR-COST-052 | static analysis | ● active (amended) |
| TERR-PASS-053 | static analysis | ● active |
| TERR-MOVE-054 | static analysis | ● active |
| TERR-MOVE-055 | static analysis | ● active (amended) |
| TERR-MOVE-056 | static analysis | ● active |
| TERR-MOVE-057 | static analysis | ● active (amended, superseded) |
| TERR-MOVE-058 | static analysis | ● active (amended) |
| TERR-LIGHT-059 | static analysis | ● active |
| TERR-LIGHT-060 | static analysis | ● active |
| TERR-LIGHT-061 | static analysis | ● active (amended, partially retracted) |
| TERR-LIGHT-062 | static analysis | ● active |
| TERR-LIGHT-063 | static analysis | ● active |
| TERR-LIGHT-064 | static analysis | ● active (amended, partially retracted) |
| TERR-SPR-065 | static analysis | ✔ promoted (partially retracted) |
| TERR-SPR-066 | static analysis | ● active |
| TERR-SPR-067 | static analysis | ● active (amended) |
| TERR-STRUCT-068 | static analysis | ● active (amended, superseded) |
| TERR-STRUCT-069 | static analysis | ● active |
| TERR-STRUCT-070 | static analysis | ● active (amended, partially retracted) |
| TERR-STRUCT-071 | static analysis | ● active (amended) |
| TERR-STRUCT-072 | static analysis | ● active (amended) |
| TERR-PASS-073 | static analysis | ● active (amended, partially retracted) |
| TERR-STRUCT-074 | static analysis | ● active (amended) |
| TERR-STRUCT-075 | static analysis | ● active (superseded) |
| TERR-STRUCT-076 | static analysis | ● active |
| TERR-STRUCT-077 | static analysis | ● active (amended, superseded) |
| TERR-STRUCT-078 | static analysis | ● active |
| TERR-TILE-079 | static analysis | ● active (amended, superseded) |
| TERR-FOG-080 | static analysis | ● active (superseded) |
| TERR-FOG-081 | static analysis | ● active (superseded) |
| TERR-FOG-082 | static analysis | ● active (partially retracted) |
| TERR-FOG-083 | static analysis | ● active |
| TERR-FOG-084 | static analysis | ● active |
| TERR-FOG-085 | static analysis | ● active |
| TERR-FOG-086 | static analysis | ● active (amended, partially retracted) |
| TERR-FOG-087 | static analysis | ● active (partially retracted) |
| TERR-FOG-088 | static analysis | ● active (amended) |
| TERR-FOG-089 | static analysis | ● active (amended, partially retracted) |
| TERR-STRUCT-090 | static analysis | ● active |
| TERR-STRUCT-100 | static analysis | ● active |
| TERR-STRUCT-101 | static analysis | ● active |
| TERR-STRUCT-102 | static analysis | ● active |
| TERR-STRUCT-103 | static analysis | ● active |
| TERR-STRUCT-104 | static analysis | ✔ promoted (partially retracted) |
| TERR-STRUCT-105 | static analysis | ● active |
| TERR-STRUCT-106 | static analysis | ● active (partially retracted) |
| TERR-STRUCT-107 | static analysis | ● active |
| TERR-LIGHT-108 | static analysis | ● active |
| TERR-LIGHT-109 | static analysis | ● active (amended) |
| TERR-LIGHT-110 | static analysis | ● active (amended) |
| TERR-LIGHT-111 | static analysis | ● active |
| TERR-LIGHT-112 | static analysis | ● active (amended) |
| TERR-LIGHT-113 | static analysis | ● active |
| TERR-LIGHT-114 | static analysis | ● active |
| TERR-SIGHT-115 | static analysis | ● active |
| TERR-SIGHT-116 | static analysis | ● active |
| TERR-FOG-117 | static analysis | ● active |
| TERR-FOG-118 | static analysis | ● active |
| TERR-LIGHT-119 | static analysis | ● active |
| TERR-LIGHT-120 | static analysis | ● active |
| TERR-LIGHT-121 | static analysis | ● active |
| TERR-LIGHT-122 | static analysis | ● active |
| TERR-LIGHT-123 | static analysis | ● active |
| TERR-LIGHT-124 | static analysis | ● active |
| TERR-LIGHT-125 | mixed | ● active |
| TERR-LIGHT-126 | static analysis | ● active (amended) |
| TERR-LIGHT-127 | static analysis | ● active |
| TERR-LIGHT-128 | mixed | ● active |
| TERR-SHDW-129 | static analysis | ● active |
| TERR-SHDW-130 | static analysis | ● active |
| TERR-SHDW-131 | static analysis | ● active |
| TERR-SHDW-132 | static analysis | ● active |
| TERR-SHDW-133 | static analysis | ● active |
| TERR-SHDW-134 | static analysis | ● active |
| TERR-SHDW-135 | static analysis | ● active |
| TERR-SHDW-136 | static analysis | ● active |
| TERR-SPR-137 | static analysis | ✔ promoted (partially retracted) |
| TERR-SPR-138 | static analysis | ✔ promoted (partially retracted) |
| TERR-SPR-139 | static analysis | ✔ promoted (partially retracted) |
| TERR-SPR-140 | static analysis | ● active |
| TERR-SPR-141 | static analysis | ● active |
| TERR-FOG-142 | static analysis | ● active |
| TERR-LIGHT-143 | static analysis | ● active |
| TERR-SPR-144 | static analysis | ● active |
| TERR-FOG-145 | static analysis | ● active |
| TERR-CELLREC-146 | static analysis | ● active (amended) |
| TERR-FOOTPRINT-147 | static analysis | ● active (amended, partially retracted) |
| TERR-PASS-148 | static analysis | ● active (amended) |
| TERR-LIGHT-149 | static analysis | ● active |
| TERR-LIGHT-150 | static analysis | ● active |
| TERR-LIGHT-151 | static analysis | ● active |
| TERR-LOAD-152 | static analysis | ● active |
| TERR-STREAM-157 | static analysis | ● active |
| TERR-TILECONTROL-163 | static analysis | ✔ promoted |
| TERR-WATERBOUND-164 | static analysis | ✔ promoted |
| TERR-GFXBOUND-165 | static analysis | ✔ promoted |
| TERR-SLOTADMIT-166 | static analysis | ✔ promoted |
| TERR-WATERPASS-167 | static analysis | ✔ promoted |
| TERR-RLEBIT-168 | static analysis | ✔ promoted |
| TERR-TILECLEAR-169 | static analysis | ✔ promoted |
| TERR-DRAWSTAMP-170 | static analysis | ✔ promoted |
| TERR-DRAWGATE-171 | static analysis | ✔ promoted |
| TERR-METALIFE-175 | static analysis | ✔ promoted |
| TERR-FAMILY-187 | static analysis | ✔ promoted |
| TERR-FAMILY-188 | mixed | ✔ promoted |
| TERR-191 | static analysis | ● active (amended) |
| TERR-192 | static analysis | ● active (amended) |
| TERR-193 | static analysis | ● active (amended) |
| TERR-194 | static analysis | ● active |
| TERR-195 | static analysis | ● active |
| TERR-196 | static analysis | ● active |
| TERR-198 | static analysis | ● active |
| TERR-200 | static analysis | ● active |
| TERR-202 | static analysis | ● active |
| TERR-204 | static analysis | ● active |
| TERR-GMAP-206 | mixed | ● active |
| TERR-STRUCT-207 | mixed | ● active (partially retracted) |
| TERR-PLACE-208 | static analysis | ● active (partially retracted, amended) |
| TERR-STRUCT-210 | static analysis | ● active |
| TERR-STRUCT-211 | mixed | ● active |
| TERR-STRUCT-212 | mixed | ● active |
| TERR-216 | static analysis | ✔ promoted (branch candidate) |
| TERR-217 | static analysis | ✔ promoted (branch candidate) |
| TERR-218 | static analysis | ✔ promoted (branch candidate) |
| TERR-219 | static analysis | ✔ promoted (branch candidate) |
| TERR-220 | mixed | ✔ promoted (branch candidate) |
| TERR-221 | static analysis | ✔ promoted (branch candidate) |
| TERR-224 | static analysis | ● active (amended, branch candidate) |
| TERR-225 | static analysis | ● active (branch candidate) |
| TERR-226 | static analysis | ● active (branch candidate) |
| TERR-227 | static analysis | ● active (amended, branch candidate) |
| TERR-228 | static analysis | ✔ promoted (amended) |
| TERR-229 | static analysis | ✔ promoted |
| TERR-230 | static analysis | ✔ promoted (amended) |
| TERR-FOG-234 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-235 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-236 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-237 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-265 | mixed | ● active (branch candidate) |
| TERR-FOG-266 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-267 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-268 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-269 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-271 | static analysis | ● active (branch candidate) |
| TERR-FOG-272 | mixed | ● active (branch candidate) |
| TERR-FOG-273 | static analysis | ● active (branch candidate) |
| TERR-FOG-274 | static analysis | ● active (branch candidate) |
| TERR-FOG-275 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-276 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-279 | static analysis | ● active (branch candidate, amended) |
| TERR-FOG-280 | mixed | ● active (branch candidate, amended) |
| TERR-238 | static analysis | ✔ promoted |
| TERR-239 | static analysis | ✔ promoted |
| TERR-240 | static analysis | ✔ promoted |
| TERR-242 | static analysis | ✔ promoted (amended) |
| TERR-243 | static analysis | ✔ promoted (amended) |
| TERR-244 | static analysis | ✔ promoted (amended) |
| TERR-245 | static analysis | ✔ promoted (amended) |
| TERR-246 | static analysis | ✔ promoted (amended) |
| TERR-248 | static analysis | ● active |
| TERR-249 | static analysis | ● active |
| TERR-250 | static analysis | ● active |
| TERR-251 | static analysis | ● active (amended) |
| TERR-252 | static analysis | ● active (amended) |
| TERR-253 | static analysis | ● active |
| TERR-254 | static analysis | ● active (amended) |
| TERR-CLICK-262 | static analysis | ● active (branch candidate) |
| TERR-CLICK-263 | static analysis | ● active (amended, branch candidate) |
| TERR-LIGHT-285 | static analysis | ✔ promoted (branch candidate) |
| TERR-LIGHT-286 | static analysis | ✔ promoted (branch candidate) |
| TERR-LIGHT-287 | static analysis | ✔ promoted (branch candidate) |
| TERR-LIGHT-288 | static analysis | ✔ promoted (amended, branch candidate) |
| TERR-LIGHT-289 | static analysis | ✔ promoted (branch candidate) |
| TERR-LIGHT-290 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-291 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-292 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-293 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-294 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-295 | static analysis | ✔ promoted (branch candidate) |
| TERR-TILE-296 | static analysis | ✔ promoted (branch candidate) |
| TERR-310 | static analysis | ● active |
| TERR-299 | static analysis | ● active |
| TERRAIN-315 | static analysis | ● active |
| TERR-327 | static analysis | ✔ promoted |
| TERR-337 | static analysis | ✔ promoted (amended, branch candidate) |
| TERR-373 | static analysis | ● active (branch candidate) |
| TERR-363 | static analysis | ● active (branch candidate) |
| TERR-433 | static analysis | ● active (branch candidate) |
| TERR-423 | static analysis | ● active (branch candidate) |
| TERR-424 | static analysis | ● active (branch candidate) |
| TERR-425 | static analysis | ● active (branch candidate) |
| TERR-408 | static analysis | ● active (branch candidate) |
| TERR-438 | static analysis | ● active (branch candidate) |
| TERR-458 | static analysis | ● active (branch candidate) |
| TERR-459 | static analysis | ● active (branch candidate) |
| TERR-460 | static analysis | ● active (branch candidate) |
| TERR-488 | static analysis | ● active |

## Ledger text

| ID | Method | Status |
|---|---|---|
| TEXT-CONV-001 | static analysis | ● active (partially retracted) |
| TEXT-LANG-002 | static analysis | ● active |
| TEXT-INDEX-003 | static analysis | ● active |
| TEXT-FIT-004 | mixed | ● active (superseded) |
| TEXT-IN-005 | static analysis | ● active |
| TEXT-LOWER-006 | static analysis | ● active |
| TEXT-DOM-010 | static analysis | ● active (amended) |
| TEXT-ALIAS-011 | static analysis | ● active |
| TEXT-SEL0-012 | static analysis | ● active |
| TEXT-FIT2-013 | mixed | ● active |
| TEXT-CAP-018 | mixed | ● active |
| TEXT-API-007 | static analysis | ● active |
| TEXT-FONT3-008 | static analysis | ● active |
| TEXT-TILDE-009 | static analysis | ● active (amended, partially retracted, superseded) |
| TEXT-FONT-015 | static analysis | ● active |
| TEXT-FONT2-016 | mixed | ● active |
| TEXT-TILDE2-017 | static analysis | ● active |
| TEXT-079 | static analysis | ● active (amended) |
| TEXT-065 | static analysis | ● active |
| TEXT-066 | static analysis | ● active |
| TEXT-067 | static analysis | ● active |
| TEXT-068 | static analysis | ● active |
| TEXT-069 | mixed | ● active |
| TEXT-070 | static analysis | ● active |
| TEXT-071 | static analysis | ● active |
| TEXT-078 | static analysis | ● active |
| TEXT-ROOT-014 | mixed | ● active |
| TEXT-ITEMNAME-019 | mixed | ● active |
| TEXT-PATTERN-020 | static analysis | ● active |
| TEXT-BATTLEROOT-063 | mixed | ● active |
| TEXT-STRTAB-023 | static analysis | ● active (partially retracted) |
| TEXT-NAMETAB-026 | mixed | ● active (amended) |
| TEXT-STRTAB-030 | static analysis | ● active |
| TEXT-STRTAB-031 | static analysis | ● active |
| TEXT-UI-032 | mixed | ● active |
| TEXT-UI-033 | static analysis | ● active |
| TEXT-UI-034 | static analysis | ● active |
| TEXT-UI-035 | static analysis | ● active |
| TEXT-UI-036 | mixed | ● active (amended) |
| TEXT-UI-037 | static analysis | ● active |
| TEXT-UI-038 | static analysis | ● active |
| TEXT-UI-039 | static analysis | ● active |
| TEXT-UI-040 | static analysis | ● active |
| TEXT-UI-041 | static analysis | ● active (amended) |
| TEXT-UI-042 | static analysis | ● active |
| TEXT-UI-043 | mixed | ● active (amended) |
| TEXT-UI-044 | static analysis | ● active (amended) |
| TEXT-UI-045 | static analysis | ● active |
| TEXT-UI-046 | mixed | ● active (partially retracted) |
| TEXT-UI-047 | mixed | ● active |
| TEXT-HOVER-048 | static analysis | ● active |
| TEXT-HOVERSET-049 | static analysis | ● active |
| TEXT-HOVERCHAR-050 | static analysis | ● active |
| TEXT-HOVERROOM-051 | static analysis | ● active |
| TEXT-HOVERTEXT-052 | static analysis | ● active |
| TEXT-HOVERPAINT-053 | static analysis | ● active |
| TEXT-080 | static analysis | ● active |
| TEXT-081 | static analysis | ● active (amended) |
| TEXT-082 | static analysis | ● active (amended) |
| TEXT-083 | static analysis | ● active (amended) |
| TEXT-084 | static analysis | ● active (amended) |
| TEXT-085 | static analysis | ● active (amended) |
| TEXT-096 | static analysis | ● active (partially retracted) |
| TEXT-097 | static analysis | ● active |
| TEXT-098 | static analysis | ● active |
| TEXT-105 | static analysis | ● active |
| TEXT-106 | static analysis | ● active |
| TEXT-CHARGEN-027 | static analysis | ● active |
| TEXT-CHARGEN-028 | static analysis | ● active |
| TEXT-CHARGEN-029 | static analysis | ● active |
| TEXT-NAMEIN-024 | static analysis | ● active (amended, partially retracted) |
| TEXT-COLL-025 | mixed | ● active |
| TEXT-073 | static analysis | ● active (amended) |
| TEXT-074 | static analysis | ● active (amended) |
| TEXT-075 | static analysis | ● active (amended) |
| TEXT-076 | static analysis | ● active (amended) |
| TEXT-077 | static analysis | ● active |
| TEXT-SAVELABEL-054 | static analysis | ● active (amended) |
| TEXT-SAVELABEL-055 | static analysis | ✖ retracted |
| TEXT-SAVELABEL-057 | static analysis | ● active (amended) |
| TEXT-SAVELABEL-058 | static analysis | ● active (partially retracted) |
| TEXT-SAVELABEL-059 | static analysis | ● active (partially retracted) |
| TEXT-SAVELABEL-060 | static analysis | ● active |
| TEXT-SAVELABEL-061 | mixed | ✖ retracted |
| TEXT-086 | static analysis | ● active |
| TEXT-087 | mixed | ● active |
| TEXT-088 | static analysis | ● active (amended) |
| TEXT-089 | mixed | ● active |
| TEXT-090 | static analysis | ● active |
| TEXT-091 | static analysis | ● active |
| TEXT-092 | static analysis | ● active (partially retracted) |
| TEXT-094 | static analysis | ● active |
| TEXT-095 | static analysis | ● active |
| TEXT-099 | static analysis | ● active (amended) |
| TEXT-100 | static analysis | ● active (amended) |
| TEXT-108 | static analysis | ● active (amended) |
| TEXT-109 | mixed | ● active |
| TEXT-110 | mixed | ● active |
| TEXT-111 | static analysis | ✔ promoted (branch candidate) |
| TEXT-112 | static analysis | ✔ promoted (branch candidate) |
| TEXT-117 | mixed | ✔ promoted (branch candidate) |
| TEXT-MAPCORP-119 | mixed | ● active |
| TEXT-TAGFIELDS-120 | static analysis | ● active |
| TEXT-BROWSER-121 | static analysis | ● active |
| TEXT-127 | static analysis | ✔ promoted (branch candidate) |
| TEXT-128 | mixed | ✔ promoted (branch candidate) |
| TEXT-129 | static analysis | ✔ promoted (branch candidate) |
| TEXT-130 | mixed | ✔ promoted (branch candidate) |
| TEXT-131 | mixed | ✔ promoted (branch candidate) |
| TEXT-132 | static analysis | ✔ promoted (amended, branch candidate) |
| TEXT-133 | static analysis | ✔ promoted (branch candidate) |
| TEXT-134 | mixed | ✔ promoted (branch candidate) |
| TEXT-135 | static analysis | ✔ promoted |
| TEXT-136 | static analysis | ✔ promoted |
| TEXT-137 | static analysis | ✔ promoted (branch candidate) |
| TEXT-151 | static analysis | ● active (branch candidate, amended) |
| TEXT-152 | static analysis | ● active (branch candidate) |
| TEXT-139 | static analysis | ● active |
| TEXT-140 | static analysis | ● active |
| TEXT-266 | static analysis | ● active |
| TEXT-242 | static analysis | ● active |
| TEXT-206 | static analysis | ● active |
| TEXT-207 | static analysis | ● active |
| TEXT-208 | static analysis | ● active |
| TEXT-209 | static analysis | ● active (amended) |
| TEXT-179 | static analysis | ● active |
| TEXT-180 | static analysis | ● active |
| TEXT-230 | static analysis | ● active (amended) |
| TEXT-231 | static analysis | ● active |
| TEXT-232 | static analysis | ● active |
| TEXT-278 | static analysis | ✔ promoted |
| TEXT-194 | static analysis | ● active (amended) |
| TEXT-195 | static analysis | ● active |
| TEXT-218 | static analysis | ● active |
| TEXT-219 | static analysis | ● active |
| TEXT-220 | static analysis | ● active |
| TEXT-254 | static analysis | ● active |
| TEXT-314 | static analysis | ✔ promoted |
| TEXT-326 | static analysis | ✔ promoted |
| TEXT-327 | static analysis | ✔ promoted |
| TEXT-328 | static analysis | ✔ promoted (amended) |
| TEXT-338 | static analysis | ✔ promoted |
| TEXT-344 | static analysis | ● active (branch candidate) |
| TEXT-356 | static analysis | ● active (branch candidate) |
| TEXT-357 | static analysis | ● active (branch candidate) |
| TEXT-361 | static analysis | ● active (branch candidate) |
| TEXT-371 | static analysis | ● active (branch candidate) |
| TEXT-391 | static analysis | ● active (branch candidate) |
| TEXT-406 | static analysis | ● active (branch candidate) |
| TEXT-411 | static analysis | ● active (amended, branch candidate) |
| TEXT-412 | static analysis | ● active (branch candidate) |
| TEXT-416 | static analysis | ● active (branch candidate) |
| TEXT-461 | static analysis | ● active (branch candidate) |
| TEXT-462 | static analysis | ● active (branch candidate) |
| TEXT-456 | static analysis | ● active |
| TEXT-457 | static analysis | ● active |

## Ledger town

| ID | Method | Status |
|---|---|---|
| TOWN-467 | static analysis | ● active |
| TOWN-468 | static analysis | ● active |
| TOWN-469 | static analysis | ● active |
| TOWN-470 | mixed | ● active |
| TOWN-439 | static analysis | ✔ promoted |
| TOWN-440 | static analysis | ✔ promoted |
| TOWN-441 | static analysis | ✔ promoted |
| TOWN-442 | static analysis | ✔ promoted |
| TOWN-443 | static analysis | ✔ promoted |
| TOWN-444 | static analysis | ✔ promoted |
| TOWN-445 | static analysis | ✔ promoted |
| TOWN-446 | static analysis | ✔ promoted |
| TOWN-447 | static analysis | ✔ promoted |
| TOWN-427 | static analysis | ✔ promoted |
| TOWN-428 | static analysis | ✔ promoted |
| TOWN-429 | mixed | ✔ promoted |
| TOWN-430 | mixed | ✔ promoted |
| TOWN-431 | static analysis | ✔ promoted |
| TOWN-432 | static analysis | ✔ promoted |
| TOWN-433 | static analysis | ✔ promoted (amended) |
| TOWN-434 | static analysis | ✔ promoted |
| TOWN-415 | static analysis | ✔ promoted |
| TOWN-416 | static analysis | ✔ promoted |
| TOWN-417 | static analysis | ✔ promoted |
| TOWN-418 | static analysis | ✔ promoted |
| TOWN-419 | static analysis | ✔ promoted (amended) |
| TOWN-420 | static analysis | ✔ promoted |
| TOWN-407 | static analysis | ✔ promoted |
| TOWN-408 | static analysis | ✔ promoted |
| TOWN-409 | static analysis | ✔ promoted |
| TOWN-410 | static analysis | ✔ promoted |
| TOWN-411 | static analysis | ✔ promoted |
| TOWN-412 | static analysis | ✔ promoted (amended) |
| TOWN-413 | static analysis | ✔ promoted |
| TOWN-414 | static analysis | ✔ promoted (amended) |
| TOWN-399 | static analysis | ✔ promoted |
| TOWN-400 | static analysis | ✔ promoted |
| TOWN-401 | static analysis | ✔ promoted (amended) |
| TOWN-402 | static analysis | ✔ promoted (amended) |
| TOWN-403 | static analysis | ✔ promoted (amended) |
| TOWN-404 | static analysis | ✔ promoted |
| TOWN-405 | static analysis | ✔ promoted |
| TOWN-406 | static analysis | ✔ promoted |
| TOWN-001 | static analysis | ● active |
| TOWN-002 | static analysis | ● active |
| TOWN-003 | static analysis | ● active |
| TOWN-004 | static analysis | ● active (amended) |
| TOWN-005 | static analysis | ● active |
| TOWN-006 | static analysis | ● active |
| TOWN-007 | mixed | ● active |
| TOWN-008 | mixed | ● active |
| TOWN-009 | static analysis | ● active |
| TOWN-010 | static analysis | ● active (partially retracted, superseded) |
| TOWN-011 | static analysis | ● active |
| TOWN-012 | mixed | ● active (partially retracted) |
| TOWN-013 | static analysis | ● active |
| TOWN-014 | static analysis | ● active |
| TOWN-015 | static analysis | ● active (amended, partially retracted) |
| TOWN-016 | static analysis | ● active |
| TOWN-017 | static analysis | ● active |
| TOWN-018 | static analysis | ● active (amended) |
| TOWN-019 | static analysis | ✖ retracted |
| TOWN-020 | static analysis | ● active (amended, partially retracted) |
| TOWN-021 | static analysis | ● active |
| TOWN-022 | static analysis | ● active (partially retracted) |
| TOWN-023 | static analysis | ● active |
| TOWN-024 | static analysis | ● active |
| TOWN-025 | static analysis | ● active |
| TOWN-026 | mixed | ● active |
| TOWN-036 | static analysis | ● active (amended) |
| TOWN-037 | static analysis | ● active (amended) |
| TOWN-038 | static analysis | ● active (amended) |
| TOWN-039 | static analysis | ● active |
| TOWN-040 | static analysis | ● active (amended, partially retracted, superseded) |
| TOWN-041 | static analysis | ● active |
| TOWN-042 | static analysis | ● active (amended) |
| TOWN-043 | static analysis | ● active (amended, partially retracted, superseded) |
| TOWN-044 | static analysis | ● active |
| TOWN-045 | static analysis | ● active (amended) |
| TOWN-061 | static analysis | ● active (amended, partially retracted, superseded) |
| TOWN-062 | static analysis | ● active |
| TOWN-063 | static analysis | ● active (amended) |
| TOWN-064 | static analysis | ● active |
| TOWN-065 | static analysis | ✖ retracted |
| TOWN-066 | static analysis | ● active (partially retracted) |
| TOWN-067 | static analysis | ● active |
| TOWN-068 | static analysis | ● active (partially retracted) |
| TOWN-086 | static analysis | ● active |
| TOWN-087 | static analysis | ● active |
| TOWN-088 | static analysis | ● active |
| TOWN-089 | static analysis | ● active |
| TOWN-090 | static analysis | ● active |
| TOWN-091 | static analysis | ● active (amended, partially retracted) |
| TOWN-092 | static analysis | ● active |
| TOWN-093 | static analysis | ● active (amended, partially retracted) |
| TOWN-094 | static analysis | ● active |
| TOWN-095 | static analysis | ● active |
| TOWN-096 | static analysis | ● active |
| TOWN-116 | static analysis | ● active |
| TOWN-117 | static analysis | ● active |
| TOWN-118 | static analysis | ● active |
| TOWN-119 | static analysis | ● active (amended, superseded) |
| TOWN-120 | static analysis | ● active (amended) |
| TOWN-121 | static analysis | ● active |
| TOWN-122 | static analysis | ● active |
| TOWN-123 | static analysis | ● active |
| TOWN-124 | static analysis | ● active (amended) |
| TOWN-GENERAL-106 | static analysis | ● active |
| TOWN-GENERAL-107 | static analysis | ● active (amended) |
| TOWN-GENERAL-108 | static analysis | ● active (amended) |
| TOWN-136 | static analysis | ● active |
| TOWN-137 | static analysis | ● active |
| TOWN-138 | static analysis | ● active |
| TOWN-139 | static analysis | ● active |
| TOWN-140 | static analysis | ● active |
| TOWN-141 | static analysis | ● active |
| TOWN-142 | static analysis | ● active |
| TOWN-143 | static analysis | ● active |
| TOWN-144 | static analysis | ● active |
| TOWN-145 | mixed | ● active |
| TOWN-146 | static analysis | ● active |
| TOWN-147 | static analysis | ● active |
| TOWN-148 | static analysis | ● active |
| TOWN-149 | static analysis | ● active |
| TOWN-150 | static analysis | ● active |
| TOWN-151 | static analysis | ● active |
| TOWN-152 | static analysis | ● active (amended) |
| TOWN-153 | static analysis | ● active |
| TOWN-154 | static analysis | ● active |
| TOWN-155 | static analysis | ● active |
| TOWN-156 | static analysis | ● active |
| TOWN-157 | static analysis | ● active (amended) |
| TOWN-158 | static analysis | ● active (partially retracted) |
| TOWN-159 | static analysis | ● active (partially retracted, superseded) |
| TOWN-160 | static analysis | ● active |
| TOWN-161 | static analysis | ● active (partially retracted) |
| TOWN-162 | static analysis | ● active |
| TOWN-163 | static analysis | ● active (amended) |
| TOWN-164 | static analysis | ● active |
| TOWN-165 | static analysis | ● active |
| TOWN-181 | static analysis | ● active |
| TOWN-182 | static analysis | ● active |
| TOWN-183 | static analysis | ● active (amended, partially retracted) |
| TOWN-184 | static analysis | ● active (amended, partially retracted) |
| TOWN-185 | static analysis | ● active (amended) |
| TOWN-186 | static analysis | ● active (amended) |
| TOWN-187 | static analysis | ● active |
| TOWN-188 | static analysis | ● active (partially retracted) |
| TOWN-206 | static analysis | ● active |
| TOWN-207 | static analysis | ● active (amended) |
| TOWN-208 | static analysis | ● active |
| TOWN-209 | static analysis | ● active (amended, superseded) |
| TOWN-210 | static analysis | ● active |
| TOWN-211 | static analysis | ● active (partially retracted) |
| TOWN-214 | static analysis | ● active (partially retracted) |
| TOWN-215 | static analysis | ● active (partially retracted) |
| TOWN-216 | static analysis | ● active (amended) |
| TOWN-217 | static analysis | ● active (amended) |
| TOWN-222 | static analysis | ● active |
| TOWN-223 | static analysis | ● active (amended, partially retracted) |
| TOWN-224 | static analysis | ● active (amended, partially retracted) |
| TOWN-232 | static analysis | ● active (amended, partially retracted) |
| TOWN-233 | static analysis | ● active (amended, partially retracted) |
| TOWN-234 | static analysis | ● active |
| TOWN-235 | static analysis | ● active (amended) |
| TOWN-236 | static analysis | ● active (partially retracted) |
| TOWN-242 | static analysis | ● active |
| TOWN-243 | static analysis | ● active |
| TOWN-244 | static analysis | ● active (partially retracted) |
| TOWN-245 | static analysis | ● active (amended) |
| TOWN-246 | static analysis | ● active |
| TOWN-252 | static analysis | ● active |
| TOWN-253 | static analysis | ● active |
| TOWN-254 | static analysis | ● active |
| TOWN-255 | static analysis | ● active |
| TOWN-256 | static analysis | ● active |
| TOWN-257 | static analysis | ● active |
| TOWN-258 | static analysis | ● active |
| TOWN-259 | static analysis | ● active (amended, partially retracted) |
| TOWN-260 | static analysis | ● active |
| TOWN-261 | static analysis | ● active |
| TOWN-264 | mixed | ● active |
| TOWN-265 | mixed | ● active |
| TOWN-280 | static analysis | ● active |
| TOWN-281 | static analysis | ● active (amended) |
| TOWN-282 | static analysis | ● active (partially retracted) |
| TOWN-283 | static analysis | ● active (amended) |
| TOWN-284 | static analysis | ● active |
| TOWN-266 | static analysis | ● active |
| TOWN-312 | static analysis | ● active |
| TOWN-313 | static analysis | ● active |
| TOWN-314 | static analysis | ● active |
| TOWN-328 | static analysis | ● active |
| TOWN-329 | static analysis | ● active |
| TOWN-330 | static analysis | ● active |
| TOWN-331 | static analysis | ● active |
| TOWN-332 | static analysis | ● active |
| TOWN-333 | static analysis | ● active |
| TOWN-344 | static analysis | ● active |
| TOWN-345 | static analysis | ● active |
| TOWN-346 | static analysis | ● active |
| TOWN-347 | static analysis | ● active (amended, partially retracted) |
| TOWN-348 | static analysis | ● active (partially retracted) |
| TOWN-349 | static analysis | ● active |
| TOWN-350 | static analysis | ● active (amended) |
| TOWN-351 | static analysis | ● active (amended, partially retracted) |
| TOWN-352 | static analysis | ● active |
| TOWN-353 | static analysis | ● active |
| TOWN-354 | static analysis | ● active |
| TOWN-355 | static analysis | ● active |
| TOWN-356 | static analysis | ● active |
| TOWN-357 | static analysis | ● active |
| TOWN-358 | static analysis | ● active |
| TOWN-359 | mixed | ● active |
| TOWN-360 | static analysis | ● active |
| TOWN-372 | static analysis | ● active |
| TOWN-373 | static analysis | ● active (amended) |
| TOWN-379 | static analysis | ● active |
| TOWN-380 | static analysis | ● active |
| TOWN-381 | static analysis | ● active |
| TOWN-382 | static analysis | ● active |
| TOWN-383 | static analysis | ● active |
| TOWN-384 | static analysis | ● active |
| TOWN-385 | static analysis | ● active |
| TOWN-391 | static analysis | ● active |
| TOWN-392 | static analysis | ● active |
| TOWN-393 | static analysis | ● active |
| TOWN-453 | static analysis | ● active |
| TOWN-OPTIONS-457 | mixed | ✔ promoted |
| TOWN-AUTOHEAL-458 | mixed | ✔ promoted |
| TOWN-GRAPHICS-459 | mixed | ✔ promoted |
| TOWN-SMOOTH-460 | static analysis | ✔ promoted |
| TOWN-473 | static analysis | ● active |
| TOWN-474 | static analysis | ● active |
| TOWN-475 | static analysis | ● active (amended) |
| TOWN-476 | static analysis | ● active |
| TOWN-477 | static analysis | ● active (amended) |
| TOWN-478 | static analysis | ● active |
| TOWN-479 | static analysis | ● active |
| TOWN-480 | static analysis | ● active (amended) |
| TOWN-481 | static analysis | ● active |
| TOWN-482 | static analysis | ● active (amended) |
| TOWN-483 | static analysis | ● active (amended) |
| TOWN-484 | static analysis | ● active (amended, partially retracted) |
| TOWN-485 | static analysis | ● active (branch candidate) |
| TOWN-486 | static analysis | ● active (branch candidate) |
| TOWN-487 | static analysis | ● active (branch candidate) |
| TOWN-489 | static analysis | ● active (branch candidate) |
| TOWN-490 | mixed | ● active (branch candidate) |
| TOWN-491 | static analysis | ● active (branch candidate) |
| TOWN-492 | static analysis | ● active (branch candidate) |
| TOWN-493 | static analysis | ● active (branch candidate) |
| TOWN-494 | static analysis | ● active (branch candidate) |
| TOWN-495 | static analysis | ● active (branch candidate) |
| TOWN-496 | mixed | ● active (amended, branch candidate) |
| TOWN-497 | static analysis | ● active (branch candidate) |
| TOWN-503 | static analysis | ● active (branch candidate) |
| TOWN-504 | static analysis | ● active (branch candidate) |
| TOWN-505 | static analysis | ● active (branch candidate) |
| TOWN-506 | static analysis | ● active (amended, branch candidate) |
| TOWN-507 | static analysis | ● active (amended, branch candidate) |
| TOWN-499 | static analysis | ● active (branch candidate, amended) |
| TOWN-500 | static analysis | ● active (branch candidate, partially retracted) |
| TOWN-501 | static analysis | ● active (branch candidate, amended) |
| TOWN-502 | static analysis | ● active (branch candidate, superseded, partially retracted) |
| TOWN-MARKER-508 | static analysis | ● active (amended, partially retracted) |
| TOWN-516 | static analysis | ✔ promoted (branch candidate) |
| TOWN-517 | static analysis | ✔ promoted (amended, branch candidate) |
| TOWN-518 | static analysis | ✔ promoted (branch candidate) |
| TOWN-519 | static analysis | ✔ promoted (branch candidate) |
| TOWN-520 | static analysis | ✔ promoted (branch candidate) |
| TOWN-521 | static analysis | ✔ promoted (branch candidate) |
| TOWN-522 | static analysis | ✔ promoted (branch candidate) |
| TOWN-523 | static analysis | ✔ promoted (branch candidate) |
| TOWN-528 | static analysis | ✔ promoted (branch candidate) |
| TOWN-529 | static analysis | ✔ promoted (branch candidate) |
| TOWN-530 | static analysis | ✔ promoted (branch candidate) |
| TOWN-531 | mixed | ✔ promoted (branch candidate) |
| TOWN-534 | static analysis | ✔ promoted (branch candidate) |
| TOWN-535 | static analysis | ✔ promoted (branch candidate, amended) |
| TOWN-536 | static analysis | ✔ promoted (branch candidate) |
| TOWN-538 | static analysis | ● active |
| TOWN-539 | static analysis | ● active (amended) |
| TOWN-540 | static analysis | ● active |
| TOWN-541 | static analysis | ● active (branch candidate) |
| TOWN-542 | static analysis | ● active (branch candidate, amended) |
| TOWN-543 | static analysis | ● active (amended, branch candidate) |
| TOWN-544 | static analysis | ● active (amended, branch candidate) |
| TOWN-547 | static analysis | ● active (branch candidate, amended) |
| TOWN-548 | static analysis | ● active (branch candidate) |
| TOWN-549 | static analysis | ● active (branch candidate) |
| TOWN-550 | static analysis | ● active (branch candidate) |
| TOWN-551 | static analysis | ● active (amended, branch candidate) |
| TOWN-552 | static analysis | ● active (branch candidate, amended) |
| TOWN-553 | mixed | ● active (branch candidate) |
| TOWN-554 | static analysis | ● active (branch candidate) |
| TOWN-ROUTE-555 | mixed | ● active |
| TOWN-ROUTE-556 | mixed | ● active |
| TOWN-ROUTE-557 | mixed | ● active |
| TOWN-ROUTE-558 | mixed | ● active |
| TOWN-ROUTE-559 | mixed | ● active |
| TOWN-ROUTE-560 | mixed | ● active |
| TOWN-ROUTE-561 | mixed | ● active |
| TOWN-563 | static analysis | ● active (branch candidate) |
| TOWN-564 | static analysis | ● active (branch candidate) |
| TOWN-565 | static analysis | ● active (branch candidate) |
| TOWN-593 | static analysis | ● active (amended) |
| TOWN-594 | static analysis | ● active |
| TOWN-595 | static analysis | ● active (amended) |
| TOWN-569 | static analysis | ● active |
| TOWN-598 | static analysis | ● active (branch candidate) |
| TOWN-605 | static analysis | ● active (branch candidate) |
| TOWN-606 | static analysis | ● active (branch candidate) |
| TOWN-607 | static analysis | ● active (branch candidate) |
| TOWN-583 | static analysis | ● active |
| TOWN-615 | static analysis | ● active |
| TOWN-616 | static analysis | ● active |
| TOWN-613 | static analysis | ● active (branch candidate) |
| TOWN-618 | static analysis | ● active |
| TOWN-628 | static analysis | ● active (amended) |
| TOWN-668 | static analysis | ● active (amended) |
| TOWN-669 | static analysis | ● active (amended) |
| TOWN-670 | static analysis | ● active |
| TOWN-671 | static analysis | ● active |
| TOWN-714 | mixed | ✔ promoted |
| TOWN-715 | static analysis | ✔ promoted (amended, partially retracted) |
| TOWN-716 | static analysis | ✔ promoted |
| TOWN-717 | static analysis | ✔ promoted (amended) |
| TOWN-718 | static analysis | ✔ promoted |
| TOWN-690 | static analysis | ● active (amended) |
| TOWN-726 | static analysis | ● active |
| TOWN-727 | static analysis | ● active (amended) |
| TOWN-728 | static analysis | ● active |
| TOWN-729 | static analysis | ● active (amended) |
| TOWN-730 | static analysis | ● active (amended) |
| TOWN-731 | static analysis | ● active (amended) |
| TOWN-732 | static analysis | ● active (amended) |
| TOWN-678 | static analysis | ● active |
| TOWN-679 | static analysis | ● active (amended, partially retracted) |
| TOWN-680 | static analysis | ● active |
| TOWN-681 | static analysis | ● active |
| TOWN-702 | static analysis | ✔ promoted (amended) |
| TOWN-703 | static analysis | ✔ promoted (amended) |
| TOWN-704 | static analysis | ✔ promoted (amended) |
| TOWN-750 | static analysis | ✔ promoted (amended) |
| TOWN-751 | static analysis | ✔ promoted |
| TOWN-752 | mixed | ✔ promoted |
| TOWN-738 | static analysis | ✔ promoted |
| TOWN-774 | static analysis | ✔ promoted (amended) |
| TOWN-786 | static analysis | ✔ promoted |
| TOWN-787 | static analysis | ✔ promoted |
| TOWN-788 | static analysis | ✔ promoted |
| TOWN-802 | static analysis | ✔ promoted |
| TOWN-814 | static analysis | ● active |
| TOWN-815 | static analysis | ● active |
| TOWN-816 | static analysis | ● active |
| TOWN-817 | static analysis | ● active |
| TOWN-806 | mixed | ✔ promoted |
| TOWN-826 | static analysis | ✔ promoted (amended, branch candidate) |
| TOWN-827 | static analysis | ✔ promoted (branch candidate, amended, partially retracted) |
| TOWN-836 | static analysis | ● active (branch candidate, amended) |
| TOWN-842 | static analysis | ● active (branch candidate) |
| TOWN-857 | static analysis | ● active (branch candidate) |
| TOWN-858 | static analysis | ● active (branch candidate) |
| TOWN-867 | static analysis | ● active (branch candidate) |
| TOWN-897 | static analysis | ● active (branch candidate) |
| TOWN-902 | static analysis | ● active (branch candidate) |
| TOWN-903 | static analysis | ● active (branch candidate) |
| TOWN-907 | static analysis | ● active (branch candidate) |
| TOWN-932 | static analysis | ● active (branch candidate) |
| TOWN-1009 | static analysis | ● active |
| TOWN-1013 | static analysis | ✔ promoted (branch candidate) |
| TOWN-1014 | static analysis | ✔ promoted (branch candidate) |
| TOWN-1015 | static analysis | ✔ promoted (branch candidate) |

## Ledger trigger

| ID | Method | Status |
|---|---|---|
| TRIG-EVAL-001 | static analysis | ● active (contested) |
| TRIG-STORE-002 | static analysis | ● active |
| TRIG-COND-003 | static analysis | ● active (amended, partially retracted) |
| TRIG-ACT-004 | static analysis | ● active (amended) |
| TRIG-GROUP-005 | static analysis | ● active (amended) |
| TRIG-CMP-006 | static analysis | ● active |
| TRIG-FIRE-007 | static analysis | ● active |
| TRIG-SAVE-008 | static analysis | ● active (partially retracted, amended) |
| TRIG-END-009 | static analysis | ● active (partially retracted, amended, superseded) |
| TRIG-BIND-010 | static analysis | ● active (amended, partially retracted) |
| TRIG-REC-011 | static analysis | ● active |
| TRIG-INI-012 | static analysis | ● active |
| TRIG-DROP-013 | static analysis | ● active (amended) |
| TRIG-DIST-014 | static analysis | ● active |
| TRIG-COUNT-015 | static analysis | ● active |
| TRIG-GRPLIST-016 | static analysis | ● active |
| TRIG-REAP-017 | static analysis | ● active (amended) |
| TRIG-EMPTY-018 | mixed | ● active |
| TRIG-DIPLO-019 | static analysis | ● active |
| TRIG-DIPLO-020 | static analysis | ● active |
| TRIG-DIPLO-021 | mixed | ● active |
| TRIG-SACK-022 | static analysis | ● active |
| TRIG-MSG-023 | static analysis | ● active |
| TRIG-DROPALL-024 | static analysis | ● active (amended) |
| TRIG-GIVEALL-025 | static analysis | ● active |
| TRIG-CAT-026 | mixed | ● active |
| TRIG-ADDITEM-027 | static analysis | ● active (amended, partially retracted, superseded) |
| TRIG-MONEY-028 | static analysis | ● active |
| TRIG-NEAREST-029 | static analysis | ● active |
| TRIG-PARAM-030 | static analysis | ● active (amended) |
| TRIG-ESCORT-031 | static analysis | ● active |
| TRIG-TARGETID-032 | mixed | ● active |
| TRIG-CAST-033 | static analysis | ● active |
| TRIG-EFFECTTIME-034 | static analysis | ● active (amended, superseded) |
| TRIG-CELLTAIL-035 | static analysis | ● active (amended, partially retracted) |
| TRIG-PROPERTY-036 | static analysis | ● active |
| TRIG-CLOSURE-037 | mixed | ✔ promoted (amended, superseded) |
| TRIG-TAKEITEM-038 | static analysis | ● active (amended, partially retracted) |
| TRIG-XFERITEM-039 | static analysis | ● active (amended, partially retracted) |
| TRIG-ITEMTEST-040 | static analysis | ● active (amended) |
| TRIG-OFFMAP-041 | static analysis | ● active |
| TRIG-RETURN-042 | static analysis | ● active |
| TRIG-MAPGROUP-043 | static analysis | ● active |
| TRIG-CASTACTOR-044 | static analysis | ● active (amended, partially retracted) |
| TRIG-CELLEFFECT-045 | static analysis | ● active |
| TRIG-INSTCENSUS-046 | mixed | ● active (partially retracted) |
| TRIG-GRPARM-047 | static analysis | ● active |
| TRIG-GRPLIMIT-048 | static analysis | ● active |
| TRIG-MSGCORPUS-049 | mixed | ● active |
| TRIG-MSGLIMIT-050 | static analysis | ● active |
| TRIG-CHECK-051 | static analysis | ● active |
| TRIG-CHECK-052 | static analysis | ● active (amended) |
| TRIG-CHECK-053 | static analysis | ● active |
| TRIG-CHECK-054 | static analysis | ● active |
| TRIG-BIND-063 | static analysis | ✔ promoted |
| TRIG-HEROORD-075 | static analysis | ● active (amended) |
| TRIG-HEROTPL-076 | static analysis | ● active |
| TRIG-HEROBIND-077 | static analysis | ● active (amended) |
| TRIG-HEROFAIL-078 | static analysis | ● active (amended) |
| TRIG-MAPORD-105 | static analysis | ● active (amended) |
| TRIG-MAPNAME-106 | static analysis | ● active |
| TRIG-MAPORD-107 | static analysis | ● active (amended) |
| TRIG-MAPORD-108 | static analysis | ● active |
| TRIG-DROPGATE-109 | static analysis | ● active |
| TRIG-MAPORD-110 | static analysis | ● active |
| TRIG-DRAGON-079 | mixed | ● active |
| TRIG-BRIGAND-080 | mixed | ● active |
| TRIG-VIP-081 | mixed | ● active |
| TRIG-TIPS-087 | static analysis | ✔ promoted (branch candidate) |
| TRIG-TIPS-088 | mixed | ✔ promoted (branch candidate) |
| TRIG-M100-095 | static analysis | ● active |
| TRIG-M100-096 | static analysis | ● active (amended) |
| TRIG-M100-097 | static analysis | ● active (amended) |
| TRIG-BINDORDER-101 | static analysis | ● active |
| TRIG-SUBZERO-102 | static analysis | ● active |
| TRIG-UNBUILTRUN-103 | static analysis | ● active (amended) |
| TRIG-M130WIN-104 | static analysis | ● active (amended) |
| TRIG-EDITTRIG-117 | static analysis | ● active |
| TRIG-EDITDEF-118 | static analysis | ● active |
| TRIG-EDITVAL-119 | static analysis | ● active (amended) |
| TRIG-EDITDEL-120 | static analysis | ● active (amended) |
| TRIG-ITEMBIND-121 | static analysis | ● active |
| TRIG-ITEMREAD-122 | static analysis | ● active |
| TRIG-ITEMREAD-123 | static analysis | ● active |
| TRIG-ITEMKEY-124 | static analysis | ● active (amended) |
| TRIG-ITEMCORPUS-125 | static analysis | ● active |
| TRIG-EDITITEM-126 | static analysis | ● active |
| TRIG-SPELLDOMAIN-141 | static analysis | ✔ promoted |
| TRIG-EFFECTDOMAIN-142 | static analysis | ✔ promoted |
| TRIG-SPELLCORPUS-143 | mixed | ✔ promoted |
| TRIG-ARMCOVER-129 | mixed | ● active |
| TRIG-CHECKGEOM-130 | static analysis | ● active |
| TRIG-LISTREAD-131 | static analysis | ● active |
| TRIG-CHECKCOUNT-132 | static analysis | ● active |
| TRIG-CELLRESULT-133 | static analysis | ● active |
| TRIG-ARMCENSUS-134 | mixed | ● active |
| TRIG-ACTIONWRITE-135 | static analysis | ● active (amended) |
| TRIG-GROUPBOUNDS-136 | static analysis | ● active |
| TRIG-ITEMGRANT-147 | static analysis | ● active (branch candidate) |
| TRIG-170 | static analysis | ● active |
| TRIG-151 | mixed | ● active |
| TRIG-215 | static analysis | ✔ promoted |
| TRIG-216 | static analysis | ✔ promoted |
| TRIG-217 | static analysis | ✔ promoted |
| TRIG-251 | static analysis | ✔ promoted |
| TRIG-239 | static analysis | ● active (branch candidate) |
| TRIG-240 | static analysis | ● active (branch candidate) |
| TRIG-241 | static analysis | ● active (branch candidate) |
| TRIG-227 | mixed | ✔ promoted |
| TRIG-228 | static analysis | ✔ promoted |
| TRIG-229 | static analysis | ✔ promoted |
| TRIG-263 | static analysis | ✔ promoted |
| TRIG-275 | static analysis | ✔ promoted |
| TRIG-276 | static analysis | ✔ promoted |
| TRIG-277 | static analysis | ✔ promoted |
| TRIG-287 | mixed | ✔ promoted |
| TRIG-291 | static analysis | ● active |
| TRIG-292 | static analysis | ● active (amended) |
| TRIG-297 | static analysis | ✔ promoted |
| TRIG-309 | static analysis | ● active (branch candidate, amended) |
| TRIG-315 | static analysis | ● active (amended, branch candidate) |
| TRIG-328 | static analysis | ● active (branch candidate) |
| TRIG-338 | static analysis | ● active (branch candidate) |
| TRIG-339 | static analysis | ● active (branch candidate) |
| TRIG-340 | static analysis | ● active (branch candidate) |
| TRIG-348 | static analysis | ● active (branch candidate) |
| TRIG-383 | static analysis | ● active (branch candidate) |
| TRIG-384 | static analysis | ● active (branch candidate) |
| TRIG-388 | static analysis | ● active (branch candidate) |
| TRIG-403 | static analysis | ● active (amended, branch candidate) |
| TRIG-423 | static analysis | ● active (branch candidate) |
| TRIG-424 | static analysis | ● active (branch candidate) |
| TRIG-425 | static analysis | ● active (branch candidate) |
| TRIG-426 | static analysis | ● active (branch candidate) |
| TRIG-456 | static analysis | ✔ promoted |
| TRIG-462 | static analysis | ✔ promoted |

## Ledger unit

| ID | Method | Status |
|---|---|---|
| UNIT-T9CTOR-110 | static analysis | ✔ promoted (amended) |
| UNIT-T9LIFE-111 | static analysis | ✔ promoted (amended) |
| UNIT-STRUCTUSE-090 | static analysis | ✔ promoted |
| UNIT-STRUCTUSE-091 | static analysis | ✔ promoted (amended) |
| UNIT-STRUCTCONT-078 | static analysis | ✔ promoted |
| UNIT-STRUCTNEXT-079 | static analysis | ✔ promoted |
| UNIT-STRUCTZERO-080 | static analysis | ✔ promoted (amended) |
| UNIT-STRUCTBOUND-081 | static analysis | ✔ promoted |
| UNIT-STRUCTCELL-070 | static analysis | ● active |
| UNIT-AREAVISIT-071 | static analysis | ● active |
| UNIT-AREADIRECT-072 | static analysis | ● active |
| UNIT-AREAHP-073 | static analysis | ● active |
| UNIT-STRUCTDETACH-074 | static analysis | ● active |
| UNIT-AREAPOP-075 | mixed | ● active |
| UNIT-STRUCTORDER-062 | static analysis | ● active |
| UNIT-STRUCTREACH-063 | static analysis | ● active |
| UNIT-STRUCTDAMAGE-064 | static analysis | ● active (amended) |
| UNIT-STRUCTDELIVERY-065 | static analysis | ● active |
| UNIT-STRUCTSTOP-066 | static analysis | ✔ promoted (amended) |
| UNIT-M10CELL-054 | static analysis | ● active |
| UNIT-M10ENTRY-055 | static analysis | ● active |
| UNIT-M10CAST-056 | static analysis | ● active |
| UNIT-M10LIFE-057 | static analysis | ● active |
| UNIT-STREAM-001 | static analysis | ● active (contested) |
| UNIT-DIFF-002 | static analysis | ● active |
| UNIT-DERIVE-003 | static analysis | ● active |
| UNIT-CTOR-004 | static analysis | ● active |
| UNIT-EQUIP-005 | static analysis | ● active |
| UNIT-COMBAT-006 | static analysis | ● active (partially retracted) |
| UNIT-SPELL-007 | static analysis | ● active |
| UNIT-PROTO-008 | static analysis | ● active |
| UNIT-OWNER-009 | static analysis | ● active (partially retracted, superseded) |
| UNIT-PANEL-010 | static analysis | ● active (superseded, partially retracted) |
| UNIT-PANEL-011 | static analysis | ● active |
| UNIT-GATE-012 | static analysis | ● active (amended) |
| UNIT-GATE-013 | static analysis | ● active |
| UNIT-GATE-014 | static analysis | ● active (amended) |
| UNIT-COMBAT-015 | static analysis | ● active |
| UNIT-WIDTH-016 | static analysis | ● active |
| UNIT-ROOT-017 | mixed | ● active |
| UNIT-M10-018 | mixed | ● active |
| UNIT-ABSORB-019 | mixed | ● active |
| UNIT-HOVER-020 | static analysis | ● active (partially retracted) |
| UNIT-VPLAYER-021 | static analysis | ● active (superseded, amended) |
| UNIT-VPLAYER-022 | static analysis | ● active |
| UNIT-CLASS-023 | static analysis | ● active |
| UNIT-RTTI-024 | mixed | ● active |
| UNIT-APPEAR-030 | static analysis | ● active |
| UNIT-APPEAR-031 | static analysis | ● active |
| UNIT-FIGURE-032 | static analysis | ● active (amended) |
| UNIT-GATE-033 | static analysis | ● active |
| UNIT-PLACE-034 | static analysis | ● active (amended) |
| UNIT-PICT-035 | static analysis | ● active |
| UNIT-PICT-036 | static analysis | ● active |
| UNIT-PICT-037 | static analysis | ● active |
| UNIT-PICT-038 | static analysis | ● active |
| UNIT-NAME-039 | static analysis | ● active |
| UNIT-NAMETAB-041 | mixed | ● active |
| UNIT-INSTNAME-040 | static analysis | ● active |
| UNIT-SPRITE-042 | static analysis | ● active |
| UNIT-VISBIT-044 | static analysis | ● active (amended, partially retracted) |
| UNIT-PLACESKILL-086 | static analysis | ● active |
| UNIT-PLACERESIST-087 | static analysis | ● active |
| UNIT-PLACEIDLE-088 | static analysis | ● active |
| UNIT-PLACEGEAR-098 | static analysis | ✔ promoted |
| UNIT-PLACEFRONTIER-099 | static analysis | ✔ promoted |
| UNIT-REGEN-130 | static analysis | ● active |
| UNIT-BIND-131 | static analysis | ● active |
| UNIT-STRUCTUSE-137 | static analysis | ● active (amended) |
| UNIT-STRUCTHIT-138 | static analysis | ● active (amended) |
| UNIT-140 | static analysis | ● active (amended) |
| UNIT-141 | static analysis | ● active |
| UNIT-142 | mixed | ● active |
| UNIT-143 | mixed | ● active |
| UNIT-144 | static analysis | ● active |
| UNIT-145 | static analysis | ● active (amended) |
| UNIT-146 | static analysis | ● active |
| UNIT-147 | static analysis | ● active (amended) |
| UNIT-148 | static analysis | ● active (amended) |
| UNIT-LOAD-159 | static analysis | ● active (amended) |
| UNIT-163 | static analysis | ● active (branch candidate) |
| UNIT-164 | static analysis | ● active (amended, branch candidate) |
| UNIT-153 | mixed | ✔ promoted |
| UNIT-154 | static analysis | ✔ promoted |
| UNIT-155 | mixed | ✔ promoted |
| UNIT-156 | static analysis | ✔ promoted |
| UNIT-167 | static analysis | ✔ promoted (branch candidate) |
| UNIT-168 | static analysis | ✔ promoted (branch candidate) |
| UNIT-176 | static analysis | ● active |
| UNIT-169 | static analysis | ✔ promoted (branch candidate) |
| UNIT-191 | static analysis | ● active |
| UNIT-214 | static analysis | ● active |
| UNIT-196 | static analysis | ● active |
| UNIT-197 | static analysis | ● active |
| UNIT-224 | static analysis | ● active (amended) |
| UNIT-225 | static analysis | ● active |
| UNIT-230 | static analysis | ● active |
| UNIT-231 | static analysis | ● active (amended) |
| UNIT-236 | static analysis | ● active |
| UNIT-239 | static analysis | ● active |
| UNIT-245 | static analysis | ● active (amended) |
| UNIT-246 | static analysis | ● active |
| UNIT-248 | static analysis | ● active |
| UNIT-251 | static analysis | ● active |
| UNIT-258 | static analysis | ● active |
| UNIT-259 | static analysis | ● active |
| UNIT-260 | static analysis | ● active |
| UNIT-268 | static analysis | ● active |
| UNIT-269 | static analysis | ● active |
| UNIT-270 | static analysis | ● active (amended) |
| UNIT-281 | static analysis | ● active (amended) |
| UNIT-282 | static analysis | ● active (amended) |
| UNIT-321 | static analysis | ● active (partially retracted, amended) |
| UNIT-322 | static analysis | ● active |
| UNIT-323 | static analysis | ● active |
| UNIT-341 | static analysis | ● active |
| UNIT-342 | static analysis | ● active (amended) |
| UNIT-343 | static analysis | ● active (amended) |
| UNIT-344 | static analysis | ● active |
| UNIT-345 | static analysis | ● active |
| UNIT-346 | static analysis | ● active (amended) |
| UNIT-351 | static analysis | ● active (amended) |
| UNIT-352 | static analysis | ● active (amended) |
| UNIT-311 | static analysis | ● active |
| UNIT-312 | static analysis | ● active |
| UNIT-313 | static analysis | ● active |
| UNIT-415 | static analysis | ● active (amended) |
| UNIT-416 | static analysis | ● active |
| UNIT-417 | static analysis | ● active |
| UNIT-361 | static analysis | ● active |
| UNIT-362 | static analysis | ● active |
| UNIT-363 | static analysis | ● active |
| UNIT-427 | static analysis | ● active |
| UNIT-428 | static analysis | ● active |
| UNIT-429 | static analysis | ● active |
| UNIT-430 | static analysis | ● active (amended) |
| UNIT-331 | static analysis | ● active |
| UNIT-332 | static analysis | ● active |
| UNIT-333 | static analysis | ● active |
| UNIT-487 | static analysis | ● active |
| UNIT-475 | static analysis | ✔ promoted |
| UNIT-476 | static analysis | ✔ promoted |
| UNIT-451 | static analysis | ✔ promoted (amended) |
| UNIT-452 | static analysis | ✔ promoted (amended) |
| UNIT-373 | static analysis | ● active |
| UNIT-374 | static analysis | ● active (amended) |
| UNIT-375 | static analysis | ● active |
| UNIT-376 | static analysis | ● active |
| UNIT-523 | static analysis | ● active (amended) |
| UNIT-524 | static analysis | ● active |
| UNIT-403 | static analysis | ● active |
| UNIT-404 | static analysis | ● active |
| UNIT-557 | static analysis | ● active |
| UNIT-558 | static analysis | ● active |
| UNIT-559 | static analysis | ● active |
| UNIT-560 | static analysis | ● active |
| UNIT-535 | static analysis | ● active |
| UNIT-391 | static analysis | ● active |
| UNIT-392 | static analysis | ● active (amended) |
| UNIT-499 | static analysis | ✔ promoted (amended) |
| UNIT-500 | static analysis | ✔ promoted (amended) |
| UNIT-439 | static analysis | ● active |
| UNIT-440 | static analysis | ● active (amended) |
| UNIT-547 | static analysis | ● active (branch candidate) |
| UNIT-603 | static analysis | ✔ promoted (amended) |
| UNIT-604 | static analysis | ✔ promoted (amended) |
| UNIT-579 | static analysis | ● active |
| UNIT-580 | static analysis | ● active |
| UNIT-581 | static analysis | ● active (amended) |
| UNIT-511 | static analysis | ● active |
| UNIT-591 | static analysis | ✔ promoted |
| UNIT-605 | mixed | ✔ promoted |
| UNIT-385 | mixed | ✔ promoted |
| UNIT-386 | static analysis | ✔ promoted |
| UNIT-387 | static analysis | ✔ promoted (amended) |
| UNIT-388 | static analysis | ✔ promoted |
| UNIT-389 | static analysis | ✔ promoted (amended) |
| UNIT-625 | static analysis | ● active (amended) |
| UNIT-626 | static analysis | ● active |
| UNIT-615 | static analysis | ● active (amended) |
| UNIT-616 | static analysis | ● active |
| UNIT-637 | static analysis | ✔ promoted (amended) |
| UNIT-649 | static analysis | ✔ promoted (amended) |
| UNIT-650 | static analysis | ✔ promoted |
| UNIT-661 | static analysis | ✔ promoted |
| UNIT-662 | static analysis | ✔ promoted |
| UNIT-685 | static analysis | ✔ promoted (amended) |
| UNIT-686 | static analysis | ✔ promoted |
| UNIT-673 | static analysis | ✔ promoted |
| UNIT-674 | static analysis | ✔ promoted (amended) |
| UNIT-675 | static analysis | ✔ promoted |
| UNIT-676 | static analysis | ✔ promoted |
| UNIT-721 | static analysis | ✔ promoted |
| UNIT-722 | static analysis | ✔ promoted (amended) |
| UNIT-723 | static analysis | ✔ promoted |
| UNIT-724 | static analysis | ✔ promoted (amended, partially retracted) |
| UNIT-709 | static analysis | ✔ promoted (amended) |
| UNIT-711 | static analysis | ✔ promoted |
| UNIT-712 | static analysis | ✔ promoted |
| UNIT-697 | static analysis | ✔ promoted (amended) |
| UNIT-698 | static analysis | ✔ promoted |
| UNIT-699 | static analysis | ✔ promoted |
| UNIT-700 | static analysis | ✔ promoted |
| UNIT-701 | static analysis | ✔ promoted |
| UNIT-733 | static analysis | ✔ promoted |
| UNIT-734 | static analysis | ✔ promoted (amended) |
| UNIT-735 | mixed | ✔ promoted |
| UNIT-740 | static analysis | ✔ promoted (amended) |
| UNIT-741 | static analysis | ✔ promoted (amended) |
| UNIT-758 | static analysis | ● active |
| UNIT-759 | static analysis | ● active |
| UNIT-760 | static analysis | ● active |
| UNIT-764 | static analysis | ✔ promoted |
| UNIT-765 | static analysis | ✔ promoted (amended) |
| UNIT-772 | mixed | ● active |
| UNIT-773 | static analysis | ● active (amended) |
| UNIT-747 | mixed | ✔ promoted |
| UNIT-749 | mixed | ✔ promoted (amended) |
| UNIT-750 | mixed | ✔ promoted |
| UNIT-786 | static analysis | ● active (amended, branch candidate) |
| UNIT-787 | static analysis | ● active (amended, branch candidate) |
| UNIT-794 | static analysis | ✔ promoted (branch candidate, amended) |
| UNIT-795 | static analysis | ✔ promoted (branch candidate) |
| UNIT-802 | static analysis | ● active (branch candidate) |
| UNIT-814 | static analysis | ● active (branch candidate) |
| UNIT-841 | static analysis | ● active (branch candidate) |
| UNIT-842 | static analysis | ● active (branch candidate) |
| UNIT-831 | static analysis | ● active (branch candidate) |
| UNIT-851 | static analysis | ● active (branch candidate) |
| UNIT-846 | static analysis | ● active (amended, branch candidate) |
| UNIT-847 | static analysis | ● active (amended, branch candidate) |
| UNIT-848 | static analysis | ● active (branch candidate) |
| UNIT-876 | static analysis | ● active (branch candidate) |
| UNIT-881 | static analysis | ● active (amended, branch candidate) |
| UNIT-891 | static analysis | ● active (branch candidate) |
| UNIT-892 | static analysis | ● active (branch candidate) |
| UNIT-901 | static analysis | ● active (branch candidate) |
| UNIT-906 | static analysis | ● active (branch candidate) |
| UNIT-907 | static analysis | ● active (branch candidate) |
| UNIT-916 | static analysis | ● active (branch candidate) |
| UNIT-936 | static analysis | ● active (branch candidate) |
| UNIT-937 | static analysis | ● active (branch candidate) |
| UNIT-938 | static analysis | ● active (branch candidate) |
| UNIT-931 | static analysis | ● active |
| UNIT-932 | static analysis | ● active |
| UNIT-933 | static analysis | ● active |
| UNIT-953 | static analysis | ✔ promoted |
| UNIT-987 | static analysis | ● active (amended) |
| UNIT-997 | mixed | ● active |
| UNIT-1005 | static analysis | ● active (amended, branch candidate) |
| UNIT-1001 | static analysis | ● active |
| UNIT-1007 | static analysis | ● active (branch candidate) |
| UNIT-1010 | static analysis | ● active (branch candidate) |
| UNIT-1011 | static analysis | ● active (branch candidate) |
| UNIT-1012 | static analysis | ● active (branch candidate) |
| UNIT-1013 | static analysis | ● active (branch candidate) |

## Ledger video

| ID | Method | Status |
|---|---|---|
| VIDEO-MUSIC-001 | observation | ✔ promoted |
| VIDEO-MUSIC-002 | observation | ✔ promoted |
| VIDEO-MUSIC-003 | observation | ✔ promoted |
| VIDEO-MUSIC-004 | observation | ✔ promoted |
| VIDEO-MUSIC-005 | observation | ✔ promoted |
| VIDEO-MUSIC-006 | observation | ✔ promoted |
| VIDEO-MUSIC-007 | observation | ✔ promoted |
| VIDEO-MUSIC-008 | observation | ✔ promoted |
| VIDEO-MUSIC-009 | observation | ✔ promoted (amended) |
| VIDEO-MUSIC-010 | observation | ✔ promoted |
| VIDEO-MUSIC-011 | observation | ✔ promoted |
| VIDEO-MUSIC-012 | observation | ✔ promoted |
| VIDEO-SFX-013 | mixed | ✔ promoted |
| VIDEO-SFX-014 | mixed | ✔ promoted |
| VIDEO-SFX-015 | mixed | ✔ promoted |
| VIDEO-SFX-016 | mixed | ✔ promoted |
| VIDEO-SFX-017 | mixed | ✔ promoted |
| VIDEO-SFX-018 | mixed | ✔ promoted |
| VIDEO-SFX-019 | mixed | ✔ promoted |
| VIDEO-SFX-020 | mixed | ✔ promoted |
| VIDEO-SFX-021 | mixed | ✔ promoted |
| VIDEO-029 | observation | ✔ promoted |
| VIDEO-030 | observation | ✔ promoted |
| VIDEO-031 | observation | ✔ promoted (amended, partially retracted) |
| VIDEO-032 | observation | ✔ promoted |
| VIDEO-033 | observation | ✔ promoted |
| VIDEO-034 | observation | ✔ promoted |
| VIDEO-035 | observation | ✔ promoted |
| VIDEO-036 | observation | ✔ promoted |
| VIDEO-045 | observation | ✔ promoted (amended, partially retracted) |
| VIDEO-046 | observation | ✔ promoted |
| VIDEO-047 | observation | ✔ promoted |
| VIDEO-048 | observation | ✔ promoted |
| VIDEO-049 | observation | ✔ promoted |
| VIDEO-050 | observation | ✔ promoted |
| VIDEO-051 | observation | ✔ promoted |
| VIDEO-SFX-053 | observation | ✔ promoted |
| VIDEO-SFX-054 | observation | ✔ promoted |
| VIDEO-MUSIC-056 | mixed | ✔ promoted |
| VIDEO-OPTIONS-057 | mixed | ✔ promoted (amended) |
| VIDEO-SFX-058 | observation | ✔ promoted |
| VIDEO-SFX-059 | observation | ✔ promoted (amended) |
| VIDEO-SFX-060 | observation | ✔ promoted |
| VIDEO-MUSIC-061 | static analysis | ● active |
| VIDEO-MUSIC-062 | static analysis | ● active |
| VIDEO-MUSIC-063 | static analysis | ● active (amended) |
| VIDEO-MUSIC-064 | static analysis | ● active |
| VIDEO-MUSIC-065 | static analysis | ● active |
| VIDEO-MUSIC-066 | static analysis | ● active |
| VIDEO-067 | static analysis | ● active (amended) |
| VIDEO-068 | static analysis | ● active (amended) |
| VIDEO-069 | static analysis | ● active (amended) |
| VIDEO-070 | static analysis | ● active (amended) |
| VIDEO-071 | static analysis | ● active (amended, partially retracted) |
| VIDEO-072 | static analysis | ● active (amended) |
| VIDEO-073 | static analysis | ● active (amended) |
| VIDEO-074 | static analysis | ● active |
| VIDEO-081 | static analysis | ● active (amended) |
| VIDEO-082 | static analysis | ● active |
| VIDEO-083 | static analysis | ● active (amended) |
| VIDEO-084 | static analysis | ● active (amended) |
| VIDEO-075 | static analysis | ● active (partially retracted, amended) |
| VIDEO-076 | static analysis | ● active (amended) |
| VIDEO-077 | static analysis | ● active (amended) |
| VIDEO-078 | static analysis | ● active |
| VIDEO-079 | static analysis | ● active |
| VIDEO-SFX-085 | static analysis | ✔ promoted |
| VIDEO-SFX-086 | static analysis | ✔ promoted (amended) |
| VIDEO-SFX-087 | static analysis | ✔ promoted |
| VIDEO-SFX-088 | static analysis | ● active |
| VIDEO-SFX-089 | static analysis | ● active |
| VIDEO-SFX-090 | static analysis | ● active |
| VIDEO-SFX-091 | static analysis | ● active |
| VIDEO-093 | static analysis | ● active (amended, branch candidate) |
| VIDEO-094 | static analysis | ● active (amended, branch candidate) |
| VIDEO-095 | static analysis | ● active (amended, branch candidate) |
| VIDEO-SFX-099 | static analysis | ● active (branch candidate) |
| VIDEO-SFX-100 | static analysis | ● active (branch candidate) |
| VIDEO-103 | static analysis | ● active (branch candidate) |
| VIDEO-104 | static analysis | ● active (branch candidate) |
| VIDEO-105 | static analysis | ● active (partially retracted, branch candidate) |
| VIDEO-108 | static analysis | ✔ promoted |
| VIDEO-109 | static analysis | ✔ promoted |
| VIDEO-110 | static analysis | ✔ promoted |
| VIDEO-111 | static analysis | ✔ promoted |
| VIDEO-112 | static analysis | ✔ promoted |
| VIDEO-113 | static analysis | ✔ promoted (amended) |
| VIDEO-114 | static analysis | ✔ promoted |
| VIDEO-124 | static analysis | ● active (branch candidate) |
| VIDEO-125 | static analysis | ● active (branch candidate) |
| VIDEO-126 | static analysis | ● active (branch candidate) |
| VIDEO-135 | static analysis | ● active (branch candidate) |
| VIDEO-136 | static analysis | ● active (branch candidate) |
| VIDEO-170 | static analysis | ● active (branch candidate) |
| VIDEO-190 | static analysis | ● active (branch candidate, amended) |
| VIDEO-191 | static analysis | ● active (branch candidate) |
| VIDEO-205 | static analysis | ● active (branch candidate, amended) |
| VIDEO-235 | static analysis | ● active (branch candidate) |
