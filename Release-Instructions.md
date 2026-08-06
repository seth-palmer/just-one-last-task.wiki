## Update Images
https://flameshot.org/docs/advanced/commandline-options/
Take a new thumbnail screenshot `flameshot gui --region 450x450+450+450`

## Release Process
1. Bump version in `info.json`
2. Update `changelog.txt`[see changelog format](https://lua-api.factorio.com/latest/auxiliary/changelog-format.html)
3. Remove debug `log()` or `game.print()` calls
4. Test on a new save and an load existing saves to make sure migrations work
  1. Run automated tests
```bash
npx factorio-test run --factorio-path ~/Games/factorio/bin/x64/factorio --mod-name "just-one-last-task" --graphics --watch
```
  2. Run through manual multiplayer tests
5. Zip the mod folder with command below `factorio-zip-mod` as `just-one-last-task_x.x.x.zip`
6. Upload zip to the Factorio mod portal
7. Push to main branch (this is last because Factorio can detect a mismatch in log version, and prevents having to redo a release).
8. Create a GitHub release with tag `vx.x.x`
9. Load save `v0.1.1` and save it in the new version as `vx.x.x`
10. Update [Release Plans](https://mods.factorio.com/mod/just-one-last-task/discussion/69bec836e32d46670cc5da64) discussion topic.

For Linux if this below function is in .bashrc file run `factorio-zip-mod` in terminal
```bash
# Factorio Modding function
mod_name="just-one-last-task"

function factorio-zip-mod() {
  # get new version from user
  read -p "Enter new version number (example 0.1.1): " mod_version

  cd ~/git-repos/
  zip -r ~/Downloads/${mod_name}_${mod_version}.zip $mod_name \
    -x "*.git*" \
    -x "*.vscode*" \
    -x "*.gitignore" \
    -x "*README.md*" \
    -x "*assets/*" \
    -x "*factorio-test-data-dir/*" \
    -x "*tests/*" \
    -x "*.luarc.json*" \
    -x "*.code-workspace*"
  echo "Mod zipped to ~/Downloads/${mod_name}_${mod_version}.zip"
}
```
