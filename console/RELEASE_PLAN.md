# Space Race — Xbox Series X|S preparation

Status: planning only; no native console build, certification or submission yet.
Working publisher brand: Create-a-Site; legal identity, territories, pricing and release dates TBD. Preserve main and existing web deployment.

## Draft concept
Colorful 2D sci-fi action platformer with alien planets, hazards, coins, power-ups and bosses. Planned scope: six planets with twelve levels each; confirm implemented scope before submission.

## Source baseline
Starbound-Explorer-v0.20.zip is highest numbered archive observed; verify newest deployed source.
The existing web archive is not a native console package. Audit editable source, assets, licenses, web-specific APIs and dependencies. Evaluate one shared console-capable engine or approved porting partner for PS5 and Xbox before committing to a migration.

## Release gates
- [ ] Owner registers at https://xbox.com/publish and completes legal and identity steps.
- [ ] Submit accurate concept, gameplay footage and demo after verifying feature scope.
- [ ] Obtain ID@Xbox approval, console GDK access and test hardware; keep restricted materials out of public repositories and ordinary CI.
- [ ] Choose port architecture and establish a reproducible native desktop prototype.
- [ ] Implement controller-first gameplay and UI; abstract input, save storage, audio, lifecycle and platform services.
- [ ] Implement platform-specific achievements/trophies, user handling and save behavior as required.
- [ ] Validate checkpoint progression, platforming, revive, limited power-ups, boss progression and controller navigation.
- [ ] Test controller disconnection, suspend/resume, safe area, accessibility, offline behavior and performance.
- [ ] Confirm all asset/audio rights, age rating, privacy disclosures, store screenshots and trailer.
- [ ] Run platform-authorized builds and hardware QA, then certification, correction and owner-approved release.

## Build policy
Do not trigger the existing browser deployment from this branch. Public CI may run nonrestricted source checks only. Do not claim a console build until a real authorized build and device test succeed.
