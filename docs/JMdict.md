# Japanese word hints

[Back to Kikitan](../README.md) · [JMdict project](https://www.edrdg.org/wiki/JMdict-EDICT_Dictionary_Project.html) · [EDRDG license](https://www.edrdg.org/edrdg/licence.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Dictionary credits and updates

The F3 listening overlay uses the Japanese and English parts of **JMdict**, copyright © Electronic Dictionary Research and Development Group (EDRDG). James William Breen and EDRDG hold copyright in the accompanying documentation. The project and its contributors do not endorse this edition.

The [F3 example](japanese-listening.png) shows how the overlay combines a sample transcript with vocabulary hints. Short dictionary meanings can have several senses. For example, the **と** in this scene means “with”.

### What ships in v2.3.0

The word list comes from [the December 21, 2026 English JMdict snapshot via jmdict-simplified](https://github.com/scriptin/jmdict-simplified/releases/tag/3.6.2%2B20261221203755). The conversion script filters readings, reduces English glosses and groups entries by grammatical role and pronunciation. The resulting `anime.tsv.gz` resource is embedded in the overlay.

The adapted dictionary is licensed under **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.en)**. If you redistribute the list, retain the credits, link the license and indicate your changes. Keep adaptations under the same license or an allowed compatible license. The application's MIT license does not replace these terms.

The installation folder contains `Notices/Japanese/NOTICE.txt`, the conversion script `make_hints.py`, the dictionary documentation `jmdict-doc.html`, the EDRDG statement `edrdg.html` and the license text `cc-by-sa-4.txt`.

### Refreshing the dictionary for release builds

For maintainers, check for updates monthly and before publishing a release. This is a manual build step. People using Kikitan receive the refreshed list by installing the updated build.

1. Compare the source date in `NOTICE.txt` with the latest [jmdict-simplified releases](https://github.com/scriptin/jmdict-simplified/releases). Check the upstream [JMdict project](https://www.edrdg.org/wiki/JMdict-EDICT_Dictionary_Project.html) and [EDRDG terms](https://www.edrdg.org/edrdg/licence.html) for changes.
2. Download the latest English `jmdict-eng` JSON ZIP. With Python 3, run `python make_hints.py path/to/jmdict-eng.zip anime.tsv.gz` in a build directory. Use the actual archive name.
3. Check that the generated list has a plausible entry count and test readings and word classes in F3. Replace the build's `Japanese/anime.tsv.gz` overlay resource. Update the source tag, date and description of changes in the notice and refresh the included documentation and license copies.
4. Rebuild the overlay and installer. Verify the hints and the files under `Notices/Japanese` in a clean installation, then distribute the refreshed build and record the data date in its release notes.
