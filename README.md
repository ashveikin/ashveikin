#### Contributions

##### FFmpeg
- **[convert mmx to sse2](https://github.com/FFmpeg/FFmpeg/commit/b9161b93b5c88bd2f6f110bb527336af9a4c0cae)** - Removed use of legacy CPU registers (mmx -> sse2) for vp8 decoder
- **[add apac test](https://github.com/ashveikin/FFmpeg/commit/5e069cf8fe41de689f4efc603e8428279950d7b2)** - Added regression test for the apac decoder and demuxer
- **[add tests for amplify filter](https://github.com/ashveikin/FFmpeg/commit/e211ef85b4ad8df638bd0c596d019569a7011757)** - Added regression test for the amplify video filter
- **[add test for cfhd](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/25527)** - Added parity test for GoPro CineForm video codec
- **[fix trac ticket](https://github.com/ashveikin/FFmpeg/commit/80fdf37806073ac99f255edf2266a916a5005df8)** **[#11586](https://trac.ffmpeg.org/ticket/11586)** - Fix DV decoder producing blocky artifacts because of wrong dv_profile selection

##### Projects
- **[thumbnailer](https://github.com/ashveikin/thumbnailer)** - This project copies the functionality of `libgnome-desktop` thumbnailing library used in different file managers using FFmpeg as a library
