**### Add ionic loadingController code**

`const loadings = await this.loadingController.create({`
      `cssClass: 'home-my-custom-class',`
      `message: '<img class="loading" width="120px" height="120px" src="assets/loader.gif" />',`
      `spinner: null`
    `});`

**### add these css in global css**

`.home-my-custom-class .loading-wrapper.sc-ion-loading-md  {`
    `-webkit-box-shadow: 0 16px 20px rgb(0 0 0 / 0%) !important;`
    `box-shadow: 0 16px 20px rgb(0 0 0 / 0%) !important;`
    `--background: #fff0 !important;`
   `}`