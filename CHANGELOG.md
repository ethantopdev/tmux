# Changelog

## [1.0.0](https://github.com/nguyen027/tmux/compare/v1.0.1...v1.0.0) (2026-06-10)


### ⚠ BREAKING CHANGES

* rewrite to use tmux native rather than bash ([#328](https://github.com/nguyen027/tmux/issues/328))

### Features

* added pane formatting model ([61ac7b5](https://github.com/nguyen027/tmux/commit/61ac7b5c9b91346a98d8d0779ac83e9670558a57))
* adding default window color option ([d7841c5](https://github.com/nguyen027/tmux/commit/d7841c5bb72291d8fa928917ca5a4c84e7a4c789))
* adding window current bg option ([9b24309](https://github.com/nguyen027/tmux/commit/9b24309a6537f12211e7a179b91a13661d750239))
* assets ([7d42e4e](https://github.com/nguyen027/tmux/commit/7d42e4eb62dba91265b7521313ce7699eccca384))
* **battery:** add battery module ([90a015e](https://github.com/nguyen027/tmux/commit/90a015ece46984db0043a366e9e25065a604184e))
* **battery:** add battery module ([51a33f5](https://github.com/nguyen027/tmux/commit/51a33f5bca28f36019efda3fbe25fa4f0681dedc))
* **components:** add user and host components ([4a9005e](https://github.com/nguyen027/tmux/commit/4a9005edec7ce263580f29d33a025316ac16ba16))
* **components:** update readme with for fonts ([4c0d7e7](https://github.com/nguyen027/tmux/commit/4c0d7e7b2c13072b5b006c907a776ab22678a61e))
* **config:** allow status bar to be disabled by default ([15ab5f2](https://github.com/nguyen027/tmux/commit/15ab5f2c6b70810d0a96a418b7acf19efa982125))
* **config:** allow status bar to be disabled by default ([1a1431b](https://github.com/nguyen027/tmux/commit/1a1431b9f6d3ce7a741e4b6f739aad513885f6fd))
* Configure pane (active) border styles ([129df09](https://github.com/nguyen027/tmux/commit/129df0934d50f6e9972fc49a79937b2290647ffd))
* Configure pane (active) border styles ([73fe6c7](https://github.com/nguyen027/tmux/commit/73fe6c76e7e6b3d65516979c34c58aeceae9fe3a))
* **cpu:** add cpu module ([8238e72](https://github.com/nguyen027/tmux/commit/8238e729e6f2f3df6caee9a80455347ac7a3016c))
* **cpu:** add cpu module ([5fa2245](https://github.com/nguyen027/tmux/commit/5fa2245b8564f61a7a660c75f5aa0bbeb5d9cb58))
* **custom:** add custom folder to gitignore ([9b7bd15](https://github.com/nguyen027/tmux/commit/9b7bd157ad55e135bdbb28e597fb2bcf689d2770))
* **custom:** add logic to load modules form custom, status and window so that the user cand define it's own modules or override any existing one ([349f0fd](https://github.com/nguyen027/tmux/commit/349f0fd4206ee9d812687d4b4f268f996c74da2a))
* **custom:** fix custom/README.md format ([d14013d](https://github.com/nguyen027/tmux/commit/d14013df707b4cab11826b8a56b466613f2985fc))
* **custom:** update docs ([589bd29](https://github.com/nguyen027/tmux/commit/589bd295bb67985b97f503fe63d605e6be1c6a35))
* **custom:** update git ignore ([c84e41f](https://github.com/nguyen027/tmux/commit/c84e41fbd7571d29e797de84b24f82f18bd1e0ce))
* **datetime:** add new date time component ([dd6c0af](https://github.com/nguyen027/tmux/commit/dd6c0afe8ad31a1d50fda2f1e2485778896ab1ff))
* **docs:** add note to kill tmux server between config reloads in order to clear global vars ([44c77d2](https://github.com/nguyen027/tmux/commit/44c77d2629296df39a70761a6e483348a6dee6e7))
* **docs:** add window current to readme contents ([0584e48](https://github.com/nguyen027/tmux/commit/0584e48f67e81606221469b43c4ddabae45883b3))
* **docs:** remove broken links from documentation ([fbd86da](https://github.com/nguyen027/tmux/commit/fbd86da49732eea7e062352f803387355aeb8fbc))
* **docs:** remove deleted setting from config3 ([2ed68b7](https://github.com/nguyen027/tmux/commit/2ed68b73449ee74c2b5d909e6763702e370029f9))
* **docs:** update docs with recent changes ([07bb90e](https://github.com/nguyen027/tmux/commit/07bb90e572195af2fc7d2b05f1d84c7d092adb9b))
* **docs:** update examples ([c28415f](https://github.com/nguyen027/tmux/commit/c28415fe3483bf1b3b58ef9b086a377ccceb363f))
* **docs:** update readme with info on how to set a module option value to null ([0d82a94](https://github.com/nguyen027/tmux/commit/0d82a94faadf8c82e82dee05fb4ac07856ca3511))
* error/warning messages on first load ([#278](https://github.com/nguyen027/tmux/issues/278)) ([74c884d](https://github.com/nguyen027/tmux/commit/74c884d4b3985f7b6c87ad2f2659de521f920c93))
* improve transparent background ([#175](https://github.com/nguyen027/tmux/issues/175)) ([8bddb84](https://github.com/nguyen027/tmux/commit/8bddb847ddff3cfa8e990afd8bc5a5f015748554))
* interpolate colors ([#208](https://github.com/nguyen027/tmux/issues/208)) ([5c0f6eb](https://github.com/nguyen027/tmux/commit/5c0f6eb223b8a1b390796f57eaf06f22baa66e7d))
* **load:** add load module based on jamesoff/tmux-loadavg ([c60b83d](https://github.com/nguyen027/tmux/commit/c60b83d2272212cff4f0130faca955aa2d8ec08b))
* **load:** add load module based on jamesoff/tmux-loadavg ([449a447](https://github.com/nguyen027/tmux/commit/449a447cb0c07239cb783eebaca7a6b1b2b6ff0f))
* make separator configurable ([619daeb](https://github.com/nguyen027/tmux/commit/619daeb503db5033805d96c109fd2ed9d3de6c71))
* **menu:** add menu style options ([#247](https://github.com/nguyen027/tmux/issues/247)) ([c7290ee](https://github.com/nguyen027/tmux/commit/c7290ee1afa67dad0d2a0319695f148dcc11b968))
* **module:** rework the session module, format code, rework module loader ([bdef0ae](https://github.com/nguyen027/tmux/commit/bdef0ae36a63ba7dfe498f2e1d3ab5f7b2ecb8a2))
* **modules:** bug fix and add inverse collor option for status right separator ([84ea256](https://github.com/nguyen027/tmux/commit/84ea25625ddf433d53361d71292d3a5fcaeb760d))
* **modules:** extract all ui components into independend modules ([eba723c](https://github.com/nguyen027/tmux/commit/eba723c30b08cdd56f15c0476a1bf164271bbb22))
* **modules:** extract common functionality between normal and selected window ([da7b2f8](https://github.com/nguyen027/tmux/commit/da7b2f894e1007f921b8c6910607a633c6971c81))
* **modules:** extract date_time module ([c2532bc](https://github.com/nguyen027/tmux/commit/c2532bc0b3517e15f72bcf716d2dfc855cf24193))
* **modules:** refactor modules and extract common functionality ([0ea979c](https://github.com/nguyen027/tmux/commit/0ea979c65fab4224a8ae76d49e288772eaf6bbee))
* **modules:** simplify parameters and use consistency in naming ([1782463](https://github.com/nguyen027/tmux/commit/17824636219c01eb65de48b685e76d80385c4414))
* **modules:** update documentation ([12bc670](https://github.com/nguyen027/tmux/commit/12bc670b7841901a2e636ae3b1a75baa1b28594f))
* **modules:** update modules to the default theme with no user config added ([76a6941](https://github.com/nguyen027/tmux/commit/76a6941ff711502dc5d2a9e683187c1396e7857e))
* **modules:** update modules to the default theme with no user config added ([bb17295](https://github.com/nguyen027/tmux/commit/bb17295f12ad5177ce01b1b731f3a1e40d87f2a9))
* **options:** add the option to set a value to null ([2301a8b](https://github.com/nguyen027/tmux/commit/2301a8b62a6ca4e5a2b40bdfe7eda0906bd98fd0))
* pane configuration ([38ee69e](https://github.com/nguyen027/tmux/commit/38ee69e5350e2da282e1c4f735d6e060b0f051f5))
* pane current format ([7784107](https://github.com/nguyen027/tmux/commit/7784107b644245d278e23a8c4f4b82aae7435dc4))
* pane default format sh ([68801a5](https://github.com/nguyen027/tmux/commit/68801a59cfe9ac5cce2298e1a9d9f80d4a40abed))
* pane enable & top/bottom ([7930557](https://github.com/nguyen027/tmux/commit/793055719004e71528913a1d622f729d5ec62111))
* pane module ([28e7574](https://github.com/nguyen027/tmux/commit/28e7574e81e477c6d58c1dcbdbe5ebca6643f216))
* **pane:** different border color if pane_synchronized ([a731e18](https://github.com/nguyen027/tmux/commit/a731e1827242cd3d6deb29373d7364b37cae48a2))
* **pane:** different border color if pane_synchronized ([b3715c9](https://github.com/nguyen027/tmux/commit/b3715c9fd2338644ebbcecadfead4af9c4250f3d))
* **pane:** revert default config to pane status off ([338874a](https://github.com/nguyen027/tmux/commit/338874a95e789ccd112a76458287ea63c4023b2b))
* README ([4a21122](https://github.com/nguyen027/tmux/commit/4a21122fff27361a9148b29e0d8ff11a397bad1a))
* releases ([#260](https://github.com/nguyen027/tmux/issues/260)) ([f5806ce](https://github.com/nguyen027/tmux/commit/f5806cedd9a9791e588e839b29f397de97a5f9bd))
* **status line themes:** Add predefined status line themes - powerline, pill shape, etc. ([158528d](https://github.com/nguyen027/tmux/commit/158528db5bd320d902d761bd6e15eb239b4b256b))
* **status, window:** add option to make overwrite status background … ([#170](https://github.com/nguyen027/tmux/issues/170)) ([96439be](https://github.com/nguyen027/tmux/commit/96439be7b908bd8eebd02958a7479aad2d326365))
* **status:** Add support for status module middle separators ([#310](https://github.com/nguyen027/tmux/issues/310)) ([4caf859](https://github.com/nguyen027/tmux/commit/4caf8593b91eead44daefc2648a86d9fef064e04))
* **status:** allow modules in left_status ([f59d132](https://github.com/nguyen027/tmux/commit/f59d13210aef3c22d76cb381b436d6b56d1356e0))
* **status:** allow modules in left_status ([c2c5d28](https://github.com/nguyen027/tmux/commit/c2c5d2835bcc32084a294c6daab2ff79e78e0de4))
* **status:** more clear variable names ([030ac8b](https://github.com/nguyen027/tmux/commit/030ac8b271119cc21cb3a216e033e11ec4c0f31a))
* **status:** window specific separator config ([#198](https://github.com/nguyen027/tmux/issues/198)) ([7fad1d7](https://github.com/nguyen027/tmux/commit/7fad1d7e20fa0e25a5f27de88c1dc86dda577a31))
* template instructions ([88eb38c](https://github.com/nguyen027/tmux/commit/88eb38c6ed1b84271a451cb658dfeee268d39908))
* **themes:** add all catppuccin themes ([61c9a5b](https://github.com/nguyen027/tmux/commit/61c9a5bd95d1150f48f5be8de2ef2986863ce450))
* **tmux:** improve posix compatibility ([100caf0](https://github.com/nguyen027/tmux/commit/100caf0aee255917654eff436d5d0149684eb55c))
* **tmux:** reduce sed complexity ([471ddcc](https://github.com/nguyen027/tmux/commit/471ddcc1031d5490913709831cb583882044570e))
* **tmux:** remove sed dependency for custom icons ([312e2c1](https://github.com/nguyen027/tmux/commit/312e2c133d3251fae7c815b2b48e066d46504069))
* **tmux:** remove sed dependency for theme loading ([b9bd155](https://github.com/nguyen027/tmux/commit/b9bd155c089a4fcc31636a486266db4c4df08f25))
* tpm (Tmux Plugin Manager) support ([#2](https://github.com/nguyen027/tmux/issues/2)) ([5584e6c](https://github.com/nguyen027/tmux/commit/5584e6cc55a19580a966eb5fdb2a468484dd69dc))
* update ([9870c71](https://github.com/nguyen027/tmux/commit/9870c71bfc0e4778240138648f1a03bae1668431))
* update README ([a3a5bf2](https://github.com/nguyen027/tmux/commit/a3a5bf2dbd8e8fbd0caec9ad2a50759bfed3ed60))
* **uptime:** add uptime module based on robhurring/tmux-uptime ([e1cfd3b](https://github.com/nguyen027/tmux/commit/e1cfd3bdaeec5d4b2bf561e688737a799665c7b9))
* **uptime:** add uptime module based on robhurring/tmux-uptime ([3200072](https://github.com/nguyen027/tmux/commit/320007259461ad9888671bd81e84b9f08ff37833))
* **uptime:** replace plugin with sed ([#163](https://github.com/nguyen027/tmux/issues/163)) ([f919b04](https://github.com/nguyen027/tmux/commit/f919b0464078a3edf969fd61475c2f4bcfa72c0f))
* warn users of whitespace in module lists ([#266](https://github.com/nguyen027/tmux/issues/266)) ([e5c709e](https://github.com/nguyen027/tmux/commit/e5c709e62f3c56fc0f42ce572a8c8b2185942cbc))
* warning when trying to load a missing module ([#244](https://github.com/nguyen027/tmux/issues/244)) ([3c1aefa](https://github.com/nguyen027/tmux/commit/3c1aefa98ed5ac06f8c89235db7d684535f8c57f))
* **weather:** add weather module for xamut/tmux-weather ([46b68bf](https://github.com/nguyen027/tmux/commit/46b68bf61482f2cbe74a1b22d833f122634385f7))
* **window_tabs_enabled:** Adding support for window tabs rather than directory tabs ([1134605](https://github.com/nguyen027/tmux/commit/1134605f64df4b0eb8cab33d2f1c96413164d177))
* **windows:** add nerd font icons for windows status ([0050c58](https://github.com/nguyen027/tmux/commit/0050c58234f8fb1d7785b3d0dd8234ecd6bea340))
* **windows:** add toggle for window status ([17ec4b4](https://github.com/nguyen027/tmux/commit/17ec4b4b2369ab5199b75b9f70b18b71a4846b4d))
* **windows:** format code ([d7f3bc1](https://github.com/nguyen027/tmux/commit/d7f3bc1d11124b7a999a7c28a9f8b03c66bf46be))


### Bug Fixes

* add missing batch options `catppuccin_pane{,_active}_border_style` ([728378d](https://github.com/nguyen027/tmux/commit/728378d253649fa30d59dc6ec6f796ede3870fbf))
* add missing batch options catppuccin_pane{,_active}_border_style ([728378d](https://github.com/nguyen027/tmux/commit/728378d253649fa30d59dc6ec6f796ede3870fbf))
* allow it to work on read-only filesystems ([e1618af](https://github.com/nguyen027/tmux/commit/e1618afcd1a928d13e737f0d41e2d4ad28c473c1))
* apply suggestions from code review ([7fad1d7](https://github.com/nguyen027/tmux/commit/7fad1d7e20fa0e25a5f27de88c1dc86dda577a31))
* better default for application.sh ([#246](https://github.com/nguyen027/tmux/issues/246)) ([c871d87](https://github.com/nguyen027/tmux/commit/c871d8708b966e30a4c68f3c45bc3535a5a7619f))
* **ci:** disable release-please draft releases ([#271](https://github.com/nguyen027/tmux/issues/271)) ([a2d34b7](https://github.com/nguyen027/tmux/commit/a2d34b709328143e5623ffee8281af0048b936fc))
* **colors:** append updates ([da6c0d7](https://github.com/nguyen027/tmux/commit/da6c0d77ec8ddf9cfb8e51dcef607380bfe19743))
* **docs:** fix typo and update docs ([225ac8e](https://github.com/nguyen027/tmux/commit/225ac8e207339d5499de655c827acb7a5532c942))
* escaping in options ([#298](https://github.com/nguyen027/tmux/issues/298)) ([90c2d75](https://github.com/nguyen027/tmux/commit/90c2d75fc7d7259a7a18966e0d3110397201b157))
* Fix missing window number position in Config 3 in README ([667b633](https://github.com/nguyen027/tmux/commit/667b633af62606fae53510bc96c29640253ef437))
* frappe ([7307d9a](https://github.com/nguyen027/tmux/commit/7307d9afc845d6cc10e606d94486a69e0ea6eb40))
* June Clean-up issues ([bdc7554](https://github.com/nguyen027/tmux/commit/bdc7554d07db566d164bfde81bac38205272f01f))
* June Clean-up issues ([eeadba7](https://github.com/nguyen027/tmux/commit/eeadba78b7a165f3338368f0106993a03aedc529))
* **kube:** escape env var ([962a9e4](https://github.com/nguyen027/tmux/commit/962a9e42e20678b3a5a54f61799cee2076619cbd))
* **load_modules:** zsh compatibility ([7012ad5](https://github.com/nguyen027/tmux/commit/7012ad50acf72fff346b3253af160ee114e92a49))
* **main:** format code ([aacc6dd](https://github.com/nguyen027/tmux/commit/aacc6ddd6862fa62b5fccd2f28e4925075d36428))
* **main:** remove old constants ([0b88b4b](https://github.com/nguyen027/tmux/commit/0b88b4b2d077c0d82625dc0700afbba77c1a40cd))
* **main:** remove old constants ([eff44a0](https://github.com/nguyen027/tmux/commit/eff44a057a343a113b231b379030a15a50df0bf2))
* **main:** use eval to load the key value pair from reading the theme ([ddbb48a](https://github.com/nguyen027/tmux/commit/ddbb48a410a5ab515b51b96e5c6084ab52fb96bb))
* **pane_builder:** use default background instead of `thm_bg` ([#204](https://github.com/nguyen027/tmux/issues/204)) ([e4b0e0e](https://github.com/nguyen027/tmux/commit/e4b0e0e51e173371c19056ac2e3011bdaef97823)), closes [#180](https://github.com/nguyen027/tmux/issues/180)
* **pomodoro_plus:** option names ([#273](https://github.com/nguyen027/tmux/issues/273)) ([03621f8](https://github.com/nguyen027/tmux/commit/03621f8f08cd486e35f3a5b97c5824dcf573ede2))
* **readme:** fix the example configurations ([#343](https://github.com/nguyen027/tmux/issues/343)) ([dc5c362](https://github.com/nguyen027/tmux/commit/dc5c3623582711f0e48721cebf1a355ca05b0915))
* **readme:** fix the version number, and fix escaping in the custom status line module docs ([#357](https://github.com/nguyen027/tmux/issues/357)) ([adc6a1e](https://github.com/nguyen027/tmux/commit/adc6a1e4d0e9a62a6a4f655492bd3e78fceda2d2))
* **readme:** remove -F when setting the status line ([#333](https://github.com/nguyen027/tmux/issues/333)) ([8b1d006](https://github.com/nguyen027/tmux/commit/8b1d006f35fb65bdfdb2daf1adb33b9c4b263f5d))
* **readme:** update the readme to include upgrade instructions ([be46fc6](https://github.com/nguyen027/tmux/commit/be46fc61d91d4aeb6324000911d1ccc23f7cc03f))
* **space:** fix isse with whitespace trimming from separators ([bfcbfa6](https://github.com/nguyen027/tmux/commit/bfcbfa692e31d417930f6c99014b2c2732977379))
* spelling ([876dcda](https://github.com/nguyen027/tmux/commit/876dcda79bad045ff5994914e1732f31b6d26ff7))
* stargazers badge ([46ad93b](https://github.com/nguyen027/tmux/commit/46ad93b644960b62bd7335f82265250efdd9ed0c))
* status module trailing space transparancy ([#250](https://github.com/nguyen027/tmux/issues/250)) ([845e91e](https://github.com/nguyen027/tmux/commit/845e91e5407b9da323c731a0034a4f613b5df676))
* **status:** support tmux-battery attached status icon ([#201](https://github.com/nguyen027/tmux/issues/201)) ([15c7f57](https://github.com/nguyen027/tmux/commit/15c7f572135f72ada9f08c60ce747d0b780fe677))
* syntax error when parent_dir enabled ([38dbcd8](https://github.com/nguyen027/tmux/commit/38dbcd812e1b0718db2b4683431eaede1ec28dbd))
* syntax error when parent_dir enabled ([3498aa6](https://github.com/nguyen027/tmux/commit/3498aa6ad8c8efec8c562e84249abc6ee2f9ca7f))
* **tmux:** rename variable to avoid naming clash ([68ae634](https://github.com/nguyen027/tmux/commit/68ae634642754d7fefe378d907aae745fa881d58))
* update method name ([8f83261](https://github.com/nguyen027/tmux/commit/8f83261b053e10c824183c53d99a37c52e5b33de))
* **uptime:** filter out singular "user" string in sed expression ([#255](https://github.com/nguyen027/tmux/issues/255)) ([41e123a](https://github.com/nguyen027/tmux/commit/41e123af0d8b91f1b7680faca3c0c8ca9e691923))
* warning `[@catppuccin](https://github.com/catppuccin)_flavour` ([#296](https://github.com/nguyen027/tmux/issues/296)) ([998e223](https://github.com/nguyen027/tmux/commit/998e223e298769b9fa016399144d2cdd5e1a15ad))
* warning `[@catppuccin](https://github.com/catppuccin)_window_status` ([#294](https://github.com/nguyen027/tmux/issues/294)) ([e507ca5](https://github.com/nguyen027/tmux/commit/e507ca516cbcd35c529b9436bf44f4282a564979))
* **window_builder:** number position left ([#205](https://github.com/nguyen027/tmux/issues/205)) ([ef77ac5](https://github.com/nguyen027/tmux/commit/ef77ac547d30e2430ceb951b7b1868c159c569e4))
* **window_status:** fix window space between text, window status, right separator ([#168](https://github.com/nguyen027/tmux/issues/168)) ([699bc8b](https://github.com/nguyen027/tmux/commit/699bc8bb378f9a46442513a15518b457c65ef22b))
* **window:** ensure the window formats are set correctly ([#331](https://github.com/nguyen027/tmux/issues/331)) ([be46fc6](https://github.com/nguyen027/tmux/commit/be46fc61d91d4aeb6324000911d1ccc23f7cc03f))


### Performance Improvements

* aggregate set-commands to one tmux call ([6ed4ba3](https://github.com/nguyen027/tmux/commit/6ed4ba37c75a33486f3f59b97280efa83fa063a7))
* batch tmux show ([#288](https://github.com/nguyen027/tmux/issues/288)) ([d3a34db](https://github.com/nguyen027/tmux/commit/d3a34db7452580ce3daf0c065b87524e2696384a)), closes [#281](https://github.com/nguyen027/tmux/issues/281)
* batch tmux show-options ([#240](https://github.com/nguyen027/tmux/issues/240)) ([4f530a5](https://github.com/nguyen027/tmux/commit/4f530a5a7546365cb8d807c1a6950f20fcf401e3))
* **load_modules:** only check relevant directories ([b7feae9](https://github.com/nguyen027/tmux/commit/b7feae9715a20c2bb64db23e652ef5485a09fcfd))
* **load_modules:** only check relevant directories ([7a1f371](https://github.com/nguyen027/tmux/commit/7a1f37100dc495f33297a433b9c50749dc2d83c6))


### Miscellaneous Chores

* **main:** release 0.4.0 ([#329](https://github.com/nguyen027/tmux/issues/329)) ([25151af](https://github.com/nguyen027/tmux/commit/25151aff2fab9861bc1138daf2ff1300bc32781c))


### Code Refactoring

* rewrite to use tmux native rather than bash ([#328](https://github.com/nguyen027/tmux/issues/328)) ([f1107db](https://github.com/nguyen027/tmux/commit/f1107dbcac0e4f5d76709bbff697c8a6574a1aa4))

## [1.0.1](https://github.com/catppuccin/tmux/compare/v1.0.0...v1.0.1) (2024-10-05)


### Bug Fixes

* **readme:** fix the example configurations ([#343](https://github.com/catppuccin/tmux/issues/343)) ([06183b3](https://github.com/catppuccin/tmux/commit/06183b31216b4ed917760b3d59565e242eee6a64))
* **readme:** fix the version number, and fix escaping in the custom status line module docs ([#357](https://github.com/catppuccin/tmux/issues/357)) ([db466f8](https://github.com/catppuccin/tmux/commit/db466f8c2dbcfdd84e501ee8274bdfdcf049d65d))

## [1.0.0](https://github.com/catppuccin/tmux/compare/v0.4.0...v1.0.0) (2024-10-02)


### Bug Fixes

* **readme:** remove -F when setting the status line ([#333](https://github.com/catppuccin/tmux/issues/333)) ([b38421f](https://github.com/catppuccin/tmux/commit/b38421fa15d8dfafecaf6f438115cfe3c1259bf0))

## [0.4.0](https://github.com/catppuccin/tmux/compare/v0.3.0...v0.4.0) (2024-10-01)


### ⚠ BREAKING CHANGES

* rewrite to use tmux native rather than bash ([#328](https://github.com/catppuccin/tmux/issues/328))

### Bug Fixes

* **readme:** update the readme to include upgrade instructions ([1bcad05](https://github.com/catppuccin/tmux/commit/1bcad05f206fb4bb9706403da24b97d2cdb64bad))
* **window:** ensure the window formats are set correctly ([#331](https://github.com/catppuccin/tmux/issues/331)) ([1bcad05](https://github.com/catppuccin/tmux/commit/1bcad05f206fb4bb9706403da24b97d2cdb64bad))


### Code Refactoring

* rewrite to use tmux native rather than bash ([#328](https://github.com/catppuccin/tmux/issues/328)) ([87fa4a0](https://github.com/catppuccin/tmux/commit/87fa4a08c5a7fdbef3130f05a8b12f0ca26d4a46))

## [0.3.0](https://github.com/catppuccin/tmux/compare/v0.2.0...v0.3.0) (2024-09-17)


### Features

* **status:** Add support for status module middle separators ([#310](https://github.com/catppuccin/tmux/issues/310)) ([1612a23](https://github.com/catppuccin/tmux/commit/1612a23174a6771ac466312eb156f83b8b89d907))
* **status:** window specific separator config ([#198](https://github.com/catppuccin/tmux/issues/198)) ([8276c5a](https://github.com/catppuccin/tmux/commit/8276c5a5e33dbbbae3d370db2f6129e20b402f8a))


### Bug Fixes

* **kube:** escape env var ([c31b9b2](https://github.com/catppuccin/tmux/commit/c31b9b2c6c7c50abbebd02b80c4fd32b2782a011))

## [0.2.0](https://github.com/catppuccin/tmux/compare/v0.1.0...v0.2.0) (2024-08-23)


### Features

* error/warning messages on first load ([#278](https://github.com/catppuccin/tmux/issues/278)) ([a2dda02](https://github.com/catppuccin/tmux/commit/a2dda02b43194aec5deddf2890c28c76b4c11ed4))
* warn users of whitespace in module lists ([#266](https://github.com/catppuccin/tmux/issues/266)) ([362a306](https://github.com/catppuccin/tmux/commit/362a306db71794f04d0995fc058bcaa094d1af70))


### Bug Fixes

* add missing batch options `catppuccin_pane{,_active}_border_style` ([3ffbc37](https://github.com/catppuccin/tmux/commit/3ffbc3700b4c1c3e2c4d015c5a51ccef555dabaf))
* add missing batch options catppuccin_pane{,_active}_border_style ([3ffbc37](https://github.com/catppuccin/tmux/commit/3ffbc3700b4c1c3e2c4d015c5a51ccef555dabaf))
* escaping in options ([#298](https://github.com/catppuccin/tmux/issues/298)) ([9b57c20](https://github.com/catppuccin/tmux/commit/9b57c2002081fff8af16b878f1369d46788c0409))
* **pomodoro_plus:** option names ([#273](https://github.com/catppuccin/tmux/issues/273)) ([51dde6e](https://github.com/catppuccin/tmux/commit/51dde6e8d4d3d8da97d915b01594a08aa4ac0cca))
* warning `[@catppuccin](https://github.com/catppuccin)_flavour` ([#296](https://github.com/catppuccin/tmux/issues/296)) ([a71f3c0](https://github.com/catppuccin/tmux/commit/a71f3c039bed8a7c49fc390a50befec5db2c4af9))
* warning `[@catppuccin](https://github.com/catppuccin)_window_status` ([9ee1695](https://github.com/catppuccin/tmux/commit/9ee1695d757c16e2f236858b8d3f88be9fb666fa))


### Performance Improvements

* batch tmux show ([#288](https://github.com/catppuccin/tmux/issues/288)) ([99013fa](https://github.com/catppuccin/tmux/commit/99013fafe6a98416079b3b84751f2eb540e17c79)), closes [#281](https://github.com/catppuccin/tmux/issues/281)
* batch tmux show-options ([3c6f6f2](https://github.com/catppuccin/tmux/commit/3c6f6f282b3bb17554dc2b4b80760b6507acfd65))

## [0.1.0](https://github.com/catppuccin/tmux/compare/v0.0.1...v0.1.0) (2024-08-04)


### Features

* releases ([#260](https://github.com/catppuccin/tmux/issues/260)) ([5fbacdf](https://github.com/catppuccin/tmux/commit/5fbacdf3559cf4496eef02aead087b3bb715e570))
