## ✅ To clear/delete the **stashed staged files** via Git CLI

If you're referring to a stash created by SourceTree or manually via `git stash`, here's what to do:

---

### 🔍 Step 1: List all your stashes

```bash
git stash list
```

You’ll see something like:

```
stash@{0}: WIP on your-branch-name: 1234567 Commit message
stash@{1}: WIP on your-branch-name: abcdef1 Another message
```

If the stash contains staged changes, it will usually show `index on ...` or `WIP on ...`.

---

### 🗑️ Step 2: Drop (delete) a specific stash

If you’re sure you don’t need it:

```bash
git stash drop stash@{0}
```

Or delete **all** stashes:

```bash
git stash clear
```

⚠️ This **cannot be undone**, so be sure you want to discard those changes.

---

### 👀 Optional: View what’s inside the stash before deleting

```bash
git stash show -p stash@{0}
```

This shows a patch (diff) of what’s in that stash.

---

## ✅ Summary of Commands

| Action             | Command                       |
| ------------------ | ----------------------------- |
| List all stashes   | `git stash list`              |
| View stash details | `git stash show -p stash@{0}` |
| Delete one stash   | `git stash drop stash@{0}`    |
| Delete all stashes | `git stash clear`             |

---

