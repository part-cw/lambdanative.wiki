# Module: [portaudio](../blob/master/modules/portaudio)

This module enables configuration of portaudio devices. This is only applicable to platforms that use the portaudio real-time audio library.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(pa-devcount)](pa-devcount) | Returns number of audio devices |
| [(pa-devinfo-name devno)](pa-devinfo-name) | Returns name of audio device |
| [(pa-devinfo-inputs devno)](pa-devinfo-inputs) | Returns number of inputs |
| [(pa-devinfo-outputs devno)](pa-devinfo-outputs) | Returns number of outputs |
| [(pa-devlist)](pa-devlist) | Returns list of audio devices |
| [(pa-devlist-outputs)](pa-devlist-outputs) | Returns list of output audio devices |
| [(pa-devlist-inputs)](pa-devlist-inputs) | Returns list of input audio devices |
| [(pa-dev-exists? devname)](pa-dev-exists-) | Check for audio device |
| [(pa-odev-exists? devname)](pa-odev-exists-) | Check for output audio device |
| [(pa-idev-exists? devname)](pa-idev-exists-) | Check for input audio device |
| [(pa-idev-set! devno)](pa-idev-set-) | Select input device |
| [(pa-odev-set! devno)](pa-odev-set-) | Select output device |
| [(pa-ichannel-set! ch1 ch2)](pa-ichannel-set-) | Select input channels |
| [(pa-ochannel-set! ch1 ch2)](pa-ochannel-set-) | Select output channels |

