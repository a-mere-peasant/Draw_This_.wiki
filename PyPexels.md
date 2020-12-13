The Pexels API is being used for the photos using Pypexels.

The documentation for Pypexels can be found [here](https://pypexels.readthedocs.io/en/latest/)

[this](https://github.com/a-mere-peasant/Draw_This_/blob/7fe9fcbedb4346f10af07a51f557617ce6a89448/pexels.py#L8)

Change the `page` and `per_page` parameters in [this line](https://github.com/a-mere-peasant/Draw_This_/blob/7fe9fcbedb4346f10af07a51f557617ce6a89448/pexels.py#L10) if you want less or more images to pick one from.

If there are no images for that word , a random photo from the curated list is chosen, again, you can change the `page` to choose from more than 10 pages, each page has only a single image, you can modify the code to work with more than one images and change the `per_page` accordingly . Look [here](https://github.com/a-mere-peasant/Draw_This_/blob/7fe9fcbedb4346f10af07a51f557617ce6a89448/pexels.py#L15)

[this](https://github.com/a-mere-peasant/Draw_This_/blob/7fe9fcbedb4346f10af07a51f557617ce6a89448/pexels.py#L33) is used to get data about the image, you can look in the documentation for PyPexels if you want to get some other info.



