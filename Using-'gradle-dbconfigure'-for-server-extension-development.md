When you're developing MarkLogic extensions, it's convenient to have them installed on MarkLogic Server automatically. The `gradle dbconfigure` command can detect changes in the `database` directory between runs. For example, if you edit `database/options/questions.json` and then run `gradle dbconfigure`, only that file is uploaded to MarkLogic Server.

To upload changes automatically every 5 seconds without explicitly running `gradle dbconfigure`, run the following command in a shell:
```bash
while true; do gradle dbconfigure ; sleep 5; done
```
With this running in the background, server configuration and extension is simply a matter of editing and saving your file, and then watching test output.