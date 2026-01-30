# npm-commands

### 1 npm install
Normal install

### 2 npm install --include-dev
Build/dev tools missing, 
- Forces devDependencies installation
- Useful when NODE_ENV=production is set

---

### 3 npm install --legacy-peer-deps
- If normal npm install not work then use this command
- Ignores peerDependency conflicts

---

### 4 npm install --force
Ignores ALL warnings & conflicts

---

| Error / Situation                   | Command to use                   | Why                   |
| ----------------------------------- | -------------------------------- | --------------------- |
| Normal install                      | `npm install`                    | Default               |
| Build/dev tools missing             | `npm install --include-dev`      | Install dev deps      |
| Peer dependency error (`ERESOLVE`)  | `npm install --legacy-peer-deps` | Ignore peer conflicts |
| Install MUST succeed no matter what | `npm install --force`            | Force everything      |
| CI build with peer issues           | `npm ci --legacy-peer-deps`      | Stable CI             |
| Last resort                         | `npm install --force`            | Risky ⚠️              |
