# Changelog

All notable changes to this project are documented in this file.

## [1.10.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.10.1) - 2026-12-21

- Added missing parameter to constructor in FeedFormat\FeedFormat ([`693ce58`](https://github.com/VerifiedJoseph/better-video-rss/commit/693ce580c664f204bda2b336952225eb65032fc2))
- Reworked Helper\Url::getFeed() to use http_build_query() ([`97854c4`](https://github.com/VerifiedJoseph/better-video-rss/commit/97854c4dc5f7df8770b8782ed02219122d92a1e1))

## [1.10.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.10.0) - 2026-12-21

- Added option for ignoring live streams ([`7770942`](https://github.com/VerifiedJoseph/better-video-rss/commit/77709425083be73e2a2f8b00eca355c8bf38c3f0))
- Dockerfile: Updated alpine from 3.24.4 to 3.25.0 ([`b1433a9`](https://github.com/VerifiedJoseph/better-video-rss/commit/b1433a9f3ef9d0c25eea3f9341399c4df06bf8dd))
- Dockerfile: Updated composer from 2.11.2 to 2.11.3 ([`4253864`](https://github.com/VerifiedJoseph/better-video-rss/commit/4253864ca0c1176a63b4b3a2c3971d781a4aa90c))

## [1.9.4](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.9.4) - 2026-03-02

- Updated minimum php version from 8.2 to 8.3 ([#548](https://github.com/VerifiedJoseph/better-video-rss/pull/548), [`2f01e7d`](https://github.com/VerifiedJoseph/better-video-rss/commit/2f01e7deba175d68279ef9f7b08bc8c541a57893))
- Dockerfile: Updated composer from 2.8 to 2.9 ([#536](https://github.com/VerifiedJoseph/better-video-rss/pull/536), [`d69eeec`](https://github.com/VerifiedJoseph/better-video-rss/commit/d69eeec34913acb44348c13736b74ea9ef86fe87))
- Dockerfile: Updated alpine from 3.23.2 to 3.23.3 ([#561](https://github.com/VerifiedJoseph/better-video-rss/pull/561), [`3cf6903`](https://github.com/VerifiedJoseph/better-video-rss/commit/3cf69039abb97c6f5e0d2f83825ad7ebbfa6ead1))
- Dockerfile: Updated alpine from 3.22.2 to 3.23.2 ([#538](https://github.com/VerifiedJoseph/better-video-rss/pull/538), [`a21e78f`](https://github.com/VerifiedJoseph/better-video-rss/commit/a21e78fca66af4b65e2104d0a281a2f408c9dd81))

## [1.9.3](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.9.3) - 2025-10-20

- Dockerfile: Updated alpine from 3.22.1 to 3.22.2 ([#531](https://github.com/VerifiedJoseph/better-video-rss/pull/531), [`5e24801`](https://github.com/VerifiedJoseph/better-video-rss/commit/5e2480150a60c81c0c80d181de20389c95aa3f98))

## [1.9.2](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.9.2) - 2025-07-22

- Dockerfile: Updated alpine from 3.22.0 to 3.22.1 ([#509](https://github.com/VerifiedJoseph/better-video-rss/pull/509), [`e6958f7`](https://github.com/VerifiedJoseph/better-video-rss/commit/e6958f769a6d5fdfcde6b60129f82e40749ff866))

## [1.9.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.9.1) - 2025-06-03

- Fixed variable type error in CacheViewer class ([#503](https://github.com/VerifiedJoseph/better-video-rss/pull/503), [`3e04d1e`](https://github.com/VerifiedJoseph/better-video-rss/commit/3e04d1e4d6023bf4a23bfe9924cb5094d476821b))
- Dockerfile: Updated alpine from 3.21.3 to 3.22.0 ([#502](https://github.com/VerifiedJoseph/better-video-rss/pull/502), [`3dcebc5`](https://github.com/VerifiedJoseph/better-video-rss/commit/3dcebc573f5207ae2b203f12f287210e15f0ff32))

## [1.9.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.9.0) - 2025-03-31

- Handle HTTP errors returned by YouTube's RSS feed endpoint. ([#478](https://github.com/VerifiedJoseph/better-video-rss/pull/478), [`b35c98f`](https://github.com/VerifiedJoseph/better-video-rss/commit/b35c98f4863730e4f7453e51d452951f52012ea7))
- Dockerfile: Updated alpine from 3.21.2 to 3.21.3 ([#462](https://github.com/VerifiedJoseph/better-video-rss/pull/462), [`af3330e`](https://github.com/VerifiedJoseph/better-video-rss/commit/af3330ead6b958f9412042a90465303acba82da6))

## [1.8.8](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.8) - 2025-02-10

- Api: Strip html tags from YouTube Data API error messages. ([#457](https://github.com/VerifiedJoseph/better-video-rss/pull/457), [`21968f5`](https://github.com/VerifiedJoseph/better-video-rss/commit/21968f56a0a7d1bcc9acd4e603e0b7eddf252cf7))
- Dockerfile: Updated composer from 2.8.4 to 2.8.5 ([#451](https://github.com/VerifiedJoseph/better-video-rss/pull/451), [`29d866d`](https://github.com/VerifiedJoseph/better-video-rss/commit/29d866dcd4970d31387776f6b3f1a113e41a6534))
- Dockerfile: Updated alpine from 3.21.0 to 3.21.2 ([#447](https://github.com/VerifiedJoseph/better-video-rss/pull/447), [`1271276`](https://github.com/VerifiedJoseph/better-video-rss/commit/1271276001521c3d9bafca7091041edce7a4acf6))

## [1.8.7](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.7) - 2024-12-30

- Dockerfile: Fixed setting file ownership ([#436](https://github.com/VerifiedJoseph/better-video-rss/pull/436), [`eb3ec4e`](https://github.com/VerifiedJoseph/better-video-rss/commit/eb3ec4e3cf07772f5574d11b2f6c594979bfaba3))

## [1.8.6](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.6) - 2024-12-30

- Dockerfile: Updated alpine from 3.20.3 to 3.21.0 ([#428](https://github.com/VerifiedJoseph/better-video-rss/pull/428), [`b06cdfd`](https://github.com/VerifiedJoseph/better-video-rss/commit/b06cdfd8dba064998f9c2cab2e1131b306608b9e))
- Dockerfile: Updated composer from 2.8.2 to 2.8.3 ([#419](https://github.com/VerifiedJoseph/better-video-rss/pull/419), [`f9e8366`](https://github.com/VerifiedJoseph/better-video-rss/commit/f9e8366f4bf82543f515bf4c54e48b27a35d41bd))
- Dockerfile: Updated composer from 2.8.3 to 2.8.4 ([#429](https://github.com/VerifiedJoseph/better-video-rss/pull/429), [`8d7903d`](https://github.com/VerifiedJoseph/better-video-rss/commit/8d7903d36df5bd1ee83a8fcb96b74ccb7d4ac18d))

## [1.8.5](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.5) - 2024-10-03

- Fixed error when YouTube API doesn't return video duration ([#412](https://github.com/VerifiedJoseph/better-video-rss/pull/412), [`9f2223f`](https://github.com/VerifiedJoseph/better-video-rss/commit/9f2223f8ed27f468fd7e4eb21c08f0e7e6c12b46))
- Dockerfile: Updated composer from 2.7.9 to 2.8.1 ([#401](https://github.com/VerifiedJoseph/better-video-rss/pull/401), [`a597b1f`](https://github.com/VerifiedJoseph/better-video-rss/commit/a597b1f34cf4c0fafa0c15e7a3a3b8c0037b7ffc))
- Dockerfile: Updated composer from 2.8.1 to 2.8.2 ([#413](https://github.com/VerifiedJoseph/better-video-rss/pull/413), [`131d75f`](https://github.com/VerifiedJoseph/better-video-rss/commit/131d75f00dd86e7a10878f7e87c9457bd71ee1d9))

## [1.8.4](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.4) - 2024-09-30

- Removed image proxy ([#392](https://github.com/VerifiedJoseph/better-video-rss/pull/392), [`6acffeb`](https://github.com/VerifiedJoseph/better-video-rss/commit/6acffebeb2d04258dba81decdbb6d753357c9142))
- Dockerfile: Updated composer from 2.7.7 to 2.7.8 ([#373](https://github.com/VerifiedJoseph/better-video-rss/pull/373), [`b111c8f`](https://github.com/VerifiedJoseph/better-video-rss/commit/b111c8f58385058fd5dfe3a6e4b387133dca5069))
- Dockerfile: Updated composer from 2.7.8 to 2.7.9 ([#385](https://github.com/VerifiedJoseph/better-video-rss/pull/385), [`10f1c4b`](https://github.com/VerifiedJoseph/better-video-rss/commit/10f1c4b614b0762b4d698f65c850b7b03364b6c4))
- Dockerfile: Updated alpine from 3.20.2 to 3.20.3 ([#386](https://github.com/VerifiedJoseph/better-video-rss/pull/386), [`1e010f8`](https://github.com/VerifiedJoseph/better-video-rss/commit/1e010f85e0f8e3541af7dae601bc1aa667b3cf86))

## [1.8.3](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.3) - 2024-07-24

- Dropped support for php 8.1 ([#355](https://github.com/VerifiedJoseph/better-video-rss/pull/355), [`b2911c3`](https://github.com/VerifiedJoseph/better-video-rss/commit/b2911c34d1a0964a985f4ad9b9e794a9c2aecdd3))
- Dockerfile: Updated alpine from 3.20.0 to 3.20.1 ([#343](https://github.com/VerifiedJoseph/better-video-rss/pull/343), [`36d0409`](https://github.com/VerifiedJoseph/better-video-rss/commit/36d0409e1fecd6d4bee2fd95f3a5749f8c75cb32))
- Dockerfile: Updated alpine from 3.20.1 to 3.20.2 ([#356](https://github.com/VerifiedJoseph/better-video-rss/pull/356), [`2dc232b`](https://github.com/VerifiedJoseph/better-video-rss/commit/2dc232b18d345394f4ab961e88125d6b732d2248))

## [1.8.2](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.2) - 2024-06-19

- Dockerfile: Updated composer from 2.7.6 to 2.7.7 ([#338](https://github.com/VerifiedJoseph/better-video-rss/pull/338), [`215fc5c`](https://github.com/VerifiedJoseph/better-video-rss/commit/215fc5c9069cbc448d2307c699a0d662bf0fa7d3))
- Dockerfile: Updated alpine from 3.19.1 to 3.20.0 ([#328](https://github.com/VerifiedJoseph/better-video-rss/pull/328), [`fcda686`](https://github.com/VerifiedJoseph/better-video-rss/commit/fcda686f4b1071f2e3479685828e10b62e7bf590))

## [1.8.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.1) - 2024-05-13

- Fixed creating YouTube API URLs for channel and playlist searches. ([#324](https://github.com/VerifiedJoseph/better-video-rss/pull/324), [`c512be1`](https://github.com/VerifiedJoseph/better-video-rss/commit/c512be16d9502cd7ebfbfb33f2551e2ef6172620))
- Dockerfile: Updated composer from 2.7.4 to 2.7.6 ([#318](https://github.com/VerifiedJoseph/better-video-rss/pull/318), [`ad1d511`](https://github.com/VerifiedJoseph/better-video-rss/commit/ad1d511d7fd223d457e2f57c8dd8e43b6356e399))

## [1.8.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.8.0) - 2024-04-29

- Add `Version` class. ([#286](https://github.com/VerifiedJoseph/better-video-rss/pull/286), [`92c047b`](https://github.com/VerifiedJoseph/better-video-rss/commit/92c047b99d9071ee5e15a64a65bb6f0d812cedfc))
- Reworked `Config` class. ([#293](https://github.com/VerifiedJoseph/better-video-rss/pull/293), [`2eafc04`](https://github.com/VerifiedJoseph/better-video-rss/commit/2eafc04a689c59732fe92dffab2b4f21608a3d51))
- Reworked `Helper\Url` class method `getApi()`. ([#294](https://github.com/VerifiedJoseph/better-video-rss/pull/294), [`b9c8446`](https://github.com/VerifiedJoseph/better-video-rss/commit/b9c8446cad952ff2a548307873e8ce2c87b54dcc))
- Replaced `Curl` class with `Http\Request` & `Http\Response`. ([#290](https://github.com/VerifiedJoseph/better-video-rss/pull/290), [`313e225`](https://github.com/VerifiedJoseph/better-video-rss/commit/313e2251a8b7cd22f352e4dd401357e1e19d3cad))
- Dockerfile: Updated composer from 2.7.2 to 2.7.4 ([#305](https://github.com/VerifiedJoseph/better-video-rss/pull/305), [`083e00d`](https://github.com/VerifiedJoseph/better-video-rss/commit/083e00de689194387bfece6e82891daaa5b2f220))

## [1.7.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.7.1) - 2024-03-18

- Dockerfile: Updated composer from 2.7.1 to 2.7.2 ([#274](https://github.com/VerifiedJoseph/better-video-rss/pull/274), [`ddfcd71`](https://github.com/VerifiedJoseph/better-video-rss/commit/ddfcd71d07da998a730e471fd5407f12c2649cba))

## [1.7.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.7.0) - 2024-03-05

- Fixed proxy.php ([#267](https://github.com/VerifiedJoseph/better-video-rss/pull/267), [`5c86c0b`](https://github.com/VerifiedJoseph/better-video-rss/commit/5c86c0b2f172acdb68e22ad6e5b3c35695f3b7da))
- Show feed title when generating feed URL. ([#262](https://github.com/VerifiedJoseph/better-video-rss/pull/262), [`a082b18`](https://github.com/VerifiedJoseph/better-video-rss/commit/a082b18f3b4aa82cb9b699f3e32e91290147c8b8))

## [1.6.5](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.5) - 2024-02-19

- Dockerfile: Updated composer from 2.6.6 to 2.7.1 ([#253](https://github.com/VerifiedJoseph/better-video-rss/pull/253), [`14ab856`](https://github.com/VerifiedJoseph/better-video-rss/commit/14ab856a367bb770cdf10874cc0ddf7351dd57d0))

## [1.6.4](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.4) - 2024-01-29

- Dockerfile: Updated alpine from 3.19.0 to 3.19.1 ([#248](https://github.com/VerifiedJoseph/better-video-rss/pull/248), [`cf5145d`](https://github.com/VerifiedJoseph/better-video-rss/commit/cf5145d719bb864dcb33dbafe139f895fb7e8273))

## [1.6.3](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.3) - 2023-12-20

- Dockerfile: Updated composer from 2.6.5 to 2.6.6 ([#232](https://github.com/VerifiedJoseph/better-video-rss/pull/232), [`6c4a04c`](https://github.com/VerifiedJoseph/better-video-rss/commit/6c4a04c9b6ef9f5371cbe268ef6926c867a093eb))

## [1.6.2](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.2) - 2023-12-08

- Dockerfile: Added health check for php-fpm. ([#224](https://github.com/VerifiedJoseph/better-video-rss/pull/224), [`1dd2728`](https://github.com/VerifiedJoseph/better-video-rss/commit/1dd2728146d97ff986047b2f4fd39fa9c1f4bad7))
- Dockerfile: Fixed entrypoint. ([#222](https://github.com/VerifiedJoseph/better-video-rss/pull/222), [`91186f8`](https://github.com/VerifiedJoseph/better-video-rss/commit/91186f8653139593e04ae5edceedc39c27cfe0dc))
- Dockerfile: Updated alpine from 3.18.5 to 3.19.0 ([#226](https://github.com/VerifiedJoseph/better-video-rss/pull/226), [`0b5bb03`](https://github.com/VerifiedJoseph/better-video-rss/commit/0b5bb03580582ef6061a5335aab65f9005b4b970))

## [1.6.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.1) - 2023-12-08

- FeedFormat: Fixed creating feed format URLs. ([#218](https://github.com/VerifiedJoseph/better-video-rss/pull/218), [`57be490`](https://github.com/VerifiedJoseph/better-video-rss/commit/57be4901c669b1fce53f5aa7d03d09212abd913d))

## [1.6.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.6.0) - 2023-12-07

- html: Updated checkbox text and layout on index page. ([#215](https://github.com/VerifiedJoseph/better-video-rss/pull/215), [`b9f67cb`](https://github.com/VerifiedJoseph/better-video-rss/commit/b9f67cb40a65c6357920177e0719029986e3fe4d))
- dockerfile: Replaced supervisor with entrypoint script. ([#213](https://github.com/VerifiedJoseph/better-video-rss/pull/213), [`23ca57e`](https://github.com/VerifiedJoseph/better-video-rss/commit/23ca57e1608773225abef24328617418d4fc5049))
- cache: Added cache format version number. ([#216](https://github.com/VerifiedJoseph/better-video-rss/pull/216), [`e0ff104`](https://github.com/VerifiedJoseph/better-video-rss/commit/e0ff104042467e948ad56e6af52f7ee5274f6bd2))

## [1.5.3](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.5.3) - 2023-12-01

- Updated alpine from 3.18.4 to 3.18.5 ([#204](https://github.com/VerifiedJoseph/better-video-rss/pull/204), [`41a0675`](https://github.com/VerifiedJoseph/better-video-rss/commit/41a067550cb8586b8baca9c7f566fa1a0840f192))

## [1.5.2](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.5.2) - 2023-11-28

- Reworked detecting video premieres. ([#198](https://github.com/VerifiedJoseph/better-video-rss/pull/198), [`e88dff8`](https://github.com/VerifiedJoseph/better-video-rss/commit/e88dff88aafd14004e2e718d5820bfa1652eb2fd))

## [1.5.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.5.1) - 2023-11-28

- Cache: Invalidate data when cache and script version numbers do not match. ([#192](https://github.com/VerifiedJoseph/better-video-rss/pull/192), [`d74e295`](https://github.com/VerifiedJoseph/better-video-rss/commit/d74e29580c61fbd78ac6bb2c571c3e442c3b75f0))
- Config: Removed method `getCacheFileExtension()`. ([#194](https://github.com/VerifiedJoseph/better-video-rss/pull/194), [`8c4c4d5`](https://github.com/VerifiedJoseph/better-video-rss/commit/8c4c4d5bb36c36abd9deb14d9c7aab694f8e7e41))

## [1.5.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.5.0) - 2023-11-28

- Added option to ignore upcoming video premieres. ([#190](https://github.com/VerifiedJoseph/better-video-rss/pull/190), [`646f876`](https://github.com/VerifiedJoseph/better-video-rss/commit/646f8764782b68f324116279f66f9eb126fcc44d))

## [1.4.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.4.0) - 2023-11-24

- Added `Page` namespace. ([#185](https://github.com/VerifiedJoseph/better-video-rss/pull/185), [`1922e38`](https://github.com/VerifiedJoseph/better-video-rss/commit/1922e38bccceea5494dcdd2b911b2246cf78d26d))

## [1.3.1](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.3.1) - 2023-11-03

- Fixed error details handling in `Api` class method `handleError()`. ([#182](https://github.com/VerifiedJoseph/better-video-rss/pull/182), [`c70e58e`](https://github.com/VerifiedJoseph/better-video-rss/commit/c70e58e95d4e5df81637728484cb7b4c195bbac4))

## [1.3.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.3.0) - 2023-11-02

- Added encoding setting in `Curl` class. ([#166](https://github.com/VerifiedJoseph/better-video-rss/pull/166), [`465fb58`](https://github.com/VerifiedJoseph/better-video-rss/commit/465fb584c681b7ad7a22ed171304284ec61ec495))
- Refactored `Fetch` class. ([#171](https://github.com/VerifiedJoseph/better-video-rss/pull/171), [`9ea74a8`](https://github.com/VerifiedJoseph/better-video-rss/commit/9ea74a854a661468edaa52b44c32334472cf26f5))
- Fixed HTTP 304 response handling in `Api` class ([#173](https://github.com/VerifiedJoseph/better-video-rss/pull/173), [`7679035`](https://github.com/VerifiedJoseph/better-video-rss/commit/76790359667ff3bec8af2b5025b72f8b83711dce))
- Fixed updating video details in `Data` class method `updateFeed()`. ([#174](https://github.com/VerifiedJoseph/better-video-rss/pull/174), [`1453623`](https://github.com/VerifiedJoseph/better-video-rss/commit/14536231c149e9c0d29ce99663e71e762d4588b4))

## [1.2.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.2.0) - 2023-10-31

- Removed dependency [`php-curl-class/php-curl-class`](https://github.com/php-curl-class/php-curl-class).
- Added `Curl` class. ([#153](https://github.com/VerifiedJoseph/better-video-rss/pull/155), [`8a1790c`](https://github.com/VerifiedJoseph/better-video-rss/commit/8a1790cbc50b9b58277fbce6d3c7614106bf5772))
- Added `Json` class. ([#161](https://github.com/VerifiedJoseph/better-video-rss/pull/161), [`0cbea78`](https://github.com/VerifiedJoseph/better-video-rss/commit/0cbea78279f186f830b1d8a76c825ce171f84e3f))
- Renamed feed format classes. ([#162](https://github.com/VerifiedJoseph/better-video-rss/pull/162), [`2e736d7`](https://github.com/VerifiedJoseph/better-video-rss/commit/2e736d71a2d1a55872fe731e57f90e9cb2026886))

## [1.1.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.1.0) - 2023-10-24

- Config: Added option to disable content security policy. ([#153](https://github.com/VerifiedJoseph/better-video-rss/pull/153), [`801aac0`](https://github.com/VerifiedJoseph/better-video-rss/commit/801aac03d6db0a425719ea49c07c0c30f48b7122))

## [1.0.0](https://github.com/VerifiedJoseph/better-video-rss/releases/tag/v1.0.0) - 2023-10-23
Initial release
