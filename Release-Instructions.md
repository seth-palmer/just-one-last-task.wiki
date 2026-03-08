## Release Process
1. Bump version in `info.json`
2. Update `changelog.txt`[see changelog format](https://lua-api.factorio.com/latest/auxiliary/changelog-format.html)
3. Remove debug `log()` calls
4. Test on a new save and an load existing saves to make sure migrations work
5. Zip the mod folder as `just-one-last-task_x.x.x.zip`
6. Upload zip to the Factorio mod portal
7. Push to main branch (this is last because Factorio can detect a mismatch in log version, and prevents having to redo a release).
8. Create a GitHub release with tag `vx.x.x`
9. Load save `v0.1.1` and save it in the new version as `vx.x.x`

For Linux if this below function is in .bashrc file run `factorio-zip-mod` in terminal
```bash
# Factorio Modding function
mod_name="just-one-last-task"
mod_version="0.1.1"
function factorio-zip-mod() {
  cd ~/git-repos/
  zip -r ~/Downloads/${mod_name}_${mod_version}.zip $mod_name \
    -x "*.git*" \
    -x "*.vscode*" \
    -x "*.gitignore" \
    -x "*README.md*" \
    -x "*assets/*" \
    -x "*.code-workspace*"
  echo "Mod zipped to ~/Downloads/${mod_name}_${mod_version}.zip"
}
```
