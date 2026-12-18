# Contributing

This is a four-member academic group repository. Each member has a dedicated folder under `members/`. Keep shared materials in `shared/` and group-wide report material in `docs/`.

## 1. Folder ownership

| Contributor | Folder to edit |
|---|---|
| Member 1 | `members/member-01/` |
| Member 2 | `members/member-02/` |
| Member 3 | `members/member-03/` |
| Member 4 | `members/member-04/` |

Do not move or overwrite another member's files without discussing it first. Only change `docs/`, `shared/`, or the root README when the group agrees.

## 2. Branch and pull-request workflow

```bash
git clone https://github.com/<OWNER>/<REPOSITORY>.git
cd <REPOSITORY>
git switch -c member-XX/your-change
```

Replace `XX` with `01`, `02`, `03`, or `04`.

After adding your files:

```bash
git add members/member-XX/
git commit -m "Add Member XX practical evidence and documentation"
git push -u origin member-XX/your-change
```

Open a pull request into `main`. In the pull request description, state which threat/configuration folders changed and list the verification evidence included.

## 3. Required files for each configuration

Each configuration folder should retain this structure:

```text
configuration-name/
├── README.md
├── commands.txt
├── practical-log.md
├── packet-tracer/
│   └── final-configuration.pkt
└── evidence/
    ├── 01-baseline.png
    ├── 02-configuration.png
    ├── 03-test-or-attack.png
    └── 04-verification.png
```

The report-derived `README.md` and `commands.txt` files have already been prepared for all eight configurations. Members should add or correct their own practical details, final Packet Tracer file(s), and actual screenshots. Do not fabricate output, test results, MAC addresses, counters, or successful verification claims.

## 4. Evidence guidance

- Use screenshots captured from the actual Cisco Packet Tracer simulation.
- Keep text readable; capture the device name and IOS command/output where relevant.
- Show the baseline, applied configuration, test/violation, recovery (when relevant), and final verification.
- Use descriptive numbered filenames, for example `01-baseline.png` and `04-final-verification.png`.
- If a screenshot is shared baseline evidence, link to `shared/evidence/baseline/` instead of duplicating it in a member folder.
- Do not include passwords, personal information, unrelated desktop content, or private chat links in screenshots.

## 5. Packet Tracer files

Keep the shared original starting topology unchanged. Save each member's working copy and final copy under that member's configuration folder. Use clear names, for example:

- `Member1_DAI_Final.pkt`
- `Member2_DHCP_Snooping_Final.pkt`
- `Northbridge_Member3_PortSecurity.pkt`
- `Member4_BPDU_Guard_Final.pkt`

If one `.pkt` file demonstrates more than one configuration, explain that in the relevant README and link to the same file from both configuration folders where appropriate.

## 6. Markdown conventions

- Keep `README.md` focused on purpose, threat mapping, configuration, verification, and evidence.
- Keep IOS command sequences in `commands.txt` so they can be copied into Packet Tracer.
- Record observed results in `practical-log.md` and distinguish observed output from expected behavior.
- Update relative links when moving files.
- Do not remove the source page references included in the existing documentation.

## 7. Review checklist

- [ ] Files are in the correct member folder.
- [ ] `commands.txt` matches the configuration actually applied.
- [ ] The final `.pkt` opens and contains the documented configuration.
- [ ] Screenshots are genuine and readable.
- [ ] The practical log distinguishes confirmed evidence from pending evidence.
- [ ] Markdown links work in GitHub.
- [ ] No secrets or unnecessary personal data are committed.
