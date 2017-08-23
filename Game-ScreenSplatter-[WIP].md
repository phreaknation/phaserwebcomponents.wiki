Create screen splatter effects for things such as blood or slime.

    // NOTE: temp example. Will formally write one up eventually.
    // manual zone. TODO: Place zones inside of the splatter for convenience
    let zone = {
      x: 100,
      y: 100,
    };
    // empty array for the created splatters.
    let splatters = [];
    // an array of images to loop and create the splatters with
    [
      'http://worldartsme.com/images/pink-splatter-clipart-1.jpg',
      'http://worldartsme.com/images/yellow-splatter-clipart-1.jpg',
      'http://worldartsme.com/images/paint-splat-clipart-1.jpg',
      'http://worldartsme.com/images/pink-splatter-clipart-1.jpg',
      'http://worldartsme.com/images/yellow-splatter-clipart-1.jpg',
      'http://worldartsme.com/images/paint-splat-clipart-1.jpg',
    ].forEach((url) => {
      let splatter = new this.game.PhaserWebComponents.components.Game.ScreenSplatter({
        game: this.game,
        options: {
          // URL of the splatter
          source: url,
          // How long until the splatter is hidden
          life: 1000,
          // CSS animation properties
          animation: {
            name: 'splatter',
            duration: '1000ms',
            delay: '0ms',
            timingFunction: 'ease-out',
            iterationCount: 1,
          },
          // Position of the platter
          position: {
            x: '0px',
            y: '0px',
          },
          // base size of the splatter
          size: {
            height:'282px',
            width: '298px',
          },
        }
      });;
      // add it to the previous array
      splatters.push(splatter);
      // make Phaser aware of the splatter
      this.game.add.existing(splatter);
    });

    // placeholder to loop through
    let splatterIndex = 0;
    let splatterInterval = setInterval(() => {
      // obvious
      if (splatterIndex === splatters.length) {
        splatterIndex = 0;
      }

      let splatter = splatters[splatterIndex];
      // Randomizes the position based on the zone.
      let x = Math.max(0, Math.min(window.innerWidth - (size.width + zone.x), Math.floor(Math.random() * window.innerWidth))) + 'px';
      let y = Math.max(0, Math.min(window.innerHeight - (size.height + zone.y), Math.floor(Math.random() * window.innerHeight))) + 'px';
      splatter.setPosition(x, y);

      // restarts the splatter animation.
      splatter.restart();
      splatterIndex++;
    }, 200);