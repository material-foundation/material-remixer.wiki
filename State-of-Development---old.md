The following maps our current state of development. Where applicable, we expect all of these features to be eventually supported on all platforms, as these define our vision for what Remixer should be.

<sub>
✅ = done
&nbsp;&nbsp;&nbsp;🕒 = in progress
&nbsp;&nbsp;&nbsp;❌ = not started
&nbsp;&nbsp;&nbsp;➖ = not applicable
</sub>

| Feature | [Android](https://github.com/material-foundation/material-remixer-android)| [iOS](https://github.com/material-foundation/material-remixer-ios/) | [Web](https://github.com/material-foundation/material-remixer-web) | Web Remote |
|:----------------------------------------------------------------|:--:|:--:|:--:|:--:|
| String variable                                                 | ✅ | ✅ | ✅ | ➖ |
| Boolean variable                                                | ✅ | ✅ | ✅ | ➖ |
| Color variable                                                  | ✅ | ✅ | ✅ | ➖ |
| Number variable                                                 | 🕒 <sup>**1**</sup> | ✅ | ✅| ➖ |
| Local storage of variable values                                | 🕒 | ✅ | ✅ | ➖ |
| Overlay UI with variable editing controls                       | ✅ | ✅ | ✅ | 🕒 |
| Cloud integration (Sync values across devices)                  | ❌ | ✅ | 🕒 | 🕒 |
| Triggers **`[to be deprecated]`**                               | ✅ <sup>**2**</sup> | ➖ | ➖ | ➖ |
| Create variables from web remote                                | ❌ | ❌ | ❌ | ❌ |
| Override configuration of existing variables from web remote    | ❌ | ❌ | ❌ | ❌ |
| Integration with design tools (Sketch et al.)                   | ❌ | ❌ | ❌ | ❌ |
| Production mode                                                 | ❌ | ❌ | ❌ | ❌ |


Notes:

<sup>1</sup> Android's SeekBar only supports integers, we're working on finding a solution that lets us use floats or implement our own.

<sup>2</sup> Triggers to be deprecated (see issue [#5](https://github.com/material-foundation/material-remixer/issues/5)).
