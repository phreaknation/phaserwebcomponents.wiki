    new this.game.PhaserWebComponents.components.Game.StatBar({
      owner: PhaserObject,
      options: {
        className: 'stamina',
        center: true,
        styles: {
          top: 0,
          left: 0
        }
      },
      watchers: [{
        name: 'stamina',
        proxy: this._.options.stamina,
      }],
    })