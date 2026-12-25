<p align="center">
  <img src="assets/logo.svg" width="112" alt="">
</p>

<h1 align="center">RecompGS</h1>

<p align="center"><b>The MyGS repo for legacy recomps.</b></p>

<p align="center">
  <img src="assets/library.jpg" width="820" alt="The MyGS library on a desktop">
</p>

<p align="center"><sub>The MyGS library. The games in this picture are invented parodies.</sub></p>

RecompGS is an add-on for [MyGS](https://github.com/my-game-station). It adds a list of recomps to the Store: projects by
other people that rebuild older games as programs for a PC. In MyGS you can search the list, read about each project,
set it up and play it from the same library as your other games.

## Add it to MyGS

Open **Settings**, **Sources**, choose **Add source** and enter:

```
https://files.mygamestation.app/recompgs/index.json
```

## Disclaimer

- **Third-party projects.** Every recomp in this list is made and maintained by its own developers. MyGS does not make them,
  is not affiliated with them, and does not endorse them.
- **Not tested by MyGS.** Being in the list does not mean that a recomp was tested, reviewed or works. You use it at your own
  risk. Report problems with a recomp to its own project.
- **No games here.** This repo holds only names, descriptions and links. It has no games, game files, keys or downloads. A
  recomp usually needs files from your own legal copy of the game.
- **Names and pictures** belong to their owners. They only say which game a project is for. Nobody who owns a game listed here is
  connected with MyGS or RecompGS.

If you maintain a listed project, or own something shown here, and want an entry changed or removed, open an issue.

## For developers

`index.json` is the list and `index.json.sig` is its signature. MyGS refuses a list whose signature does not match.
