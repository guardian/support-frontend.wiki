We use (and built) [paparazzi](https://github.com/guardian/paparazzi) as an automated parallel screenshot tool to have a birds eye overview of the site. This is invaluable when doing huge CSS changes then wanting to make sure nothing looks incredibly bananas afterwards.

<div align=center><img width="500" alt="screenshot 2019-01-28 at 6 25 56 pm" src="https://user-images.githubusercontent.com/11539094/51857677-c4458600-232a-11e9-93e1-2776be3daccd.png"></div>

## Usage
Run `yarn paparazzi` to screenshot all pages, then check the screenshots in the `/paparazzi` folder. You can add any new routes you want to screenshot inside the `.paparazzirc` file in the project root.