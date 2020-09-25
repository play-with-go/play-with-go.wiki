PWG currently uses [Github pages](https://pages.github.com/) as a static hosting to serve the front-end. If any of the guides is changed, in order to publish the website the following steps need to be followed:

1. Run `docker-compose -f docker-compose-website.yml up`

2. Once the previous command exists successfully, commit and push all the generated files in the `docs` folder. The PWG website will be updated automatically


**TODO**

Add a .dockerignore so unneeded files are not added to the docs folder