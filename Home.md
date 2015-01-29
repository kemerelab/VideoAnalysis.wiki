# Welcome to the VideoAnalysis wiki!

[TODO](todo)

## A note on file formats
I was deciding between my own format to export trajectories, etc., versus a more standardized (and perhaps more readable) format such as XML. However, when reading up on the pros and cons of XML, I started to lean more towards YAML. Now, after even more poking around, I stumbled upon whatlooked quite promising: Eet.

See [here](https://phab.enlightenment.org/phame/live/1/post/eet_compared_with_json_eet_comes_out_on_top/) for a rather convincing example of why Eet might be preferable over, say, XML.

However, that is not exactly comparing apples with apples. XML (and YAML) are human readable formats, and Eet is a binary format. Naturally, we expect it to be faster then.
