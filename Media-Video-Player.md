A styleable video player.

    new this.game.PhaserWebComponents.components.Media.VideoPlayer({
      game: this.game,
      // attach to an HTML component. Will replace what ever selector you have
      // target: secondWindow.getContainerNode().querySelector('[data-replace="videoplayer"]'),
      // attach to a phaser object.
      owner: box,
      // Any events you need to hook.
      // Events: https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Media_events
      events: {},
      options: {
        // OPTIONAL. center it on the phaser object.
        center: true,
        styles: { // OPTIONAL.
          // this is going to be moved into the code for the owner prop
          position: 'absolute',
          // this puts it 300 pixels above the initial position
          top: 300,
          // this should be fairly obvious. lol
          left: 0
        },
        videoOptions: {
          /// Video Sources
          sources: [
            "http://download.blender.org/peach/trailer/trailer_1080p.mov",
            "http://mirror.cessen.com/blender.org/peach/trailer/trailer_1080p.ogg"
          ],
          // OPTIONAL. a title if you need one
          title: "Big Buck Bunny",
          // OPTIONAL. An external link
          link: "http://peach.blender.org/",
          // OPTIONAL. Width of the video player.
          width: '400px',
          // OPTIONAL. Starts the video at the seconds position specified.
          startPosition: 10,
          // OPTIONAL. Start playing the video once it is loaded.
          autoPlay: false,
          icons: {
            // This is a simple template to handle the icons. Currently setup for fontawesome
            template: `<i class="[$icon]"></i>`,
            // These are the classes of each of the buttons that are used.
            classes: {
              // used for the sizes
              small: 'fa fa-fw',
              big: 'fa fa-fw fa-4x',

              // used for the loader
              loading: 'fa-spinner fa-pulse',

              play: 'fa-play',
              pause: 'fa-pause',
              restart: 'fa-refresh',
              stop: 'fa-stop',
              fullscreen: 'fa-expand',
              mute: 'fa-volume-off',
              volume: 'fa-volume-on',
            }
          },
        },
      }
    })