
We want more people to apply for Dev Academy and we want to understand how our marketing campaigns perform so that we can market more effectively.

Digital marketing campaigns involve distributing **content that the audience finds valuable** to build reputation and **content that links back to the devacademy.co.nz or the blog** to funnel more potential applicants to the site and through to successful application. 

Questions we might ask include:
 1. Do particlular kinds of content do a better job than others?
 2. Do particular channels (facebook, blogs, twitter, email etc) do a better job than others?
 3. [More advanced] What is the Return on Investment of marketing efforts in a particular channel? Should we cut some and focus on others?

## Organic vs Direct Marketing

By itself, Google Analytics can only give a loose answer to the above questions. We can track where visitors have arrived from but we do not know if this was *organic* -someone else shared a link to DevAcademy or if visitors came through our own efforts. 

##UTM Markers

A solution is to add UTM parameters to every link that we share. These are automatically parsed by Analytics and allow us to filter and aggregate visitors by the campaign, the shared content, and the medium through which the link was shared.

## Example

Let's say we wish to share the following piece of content:

![](http://i.imgur.com/p7WAYcd.jpg)

Images work well on twitter and facebook. So we decide to share this image on both of these channels. Let's create a utm link to pair with our image using the [Dev Academy UTM Link Builder](https://docs.google.com/spreadsheets/d/1UvPmI2jdDonCnUGiN-XkIMkCXdwExKJNBTM17U7QwFg/edit?userstoinvite=Simon.Tegg@enspiral.com&ts=56009a91&actionButton=1#gid=0)

To create a utm link we enter parameters to distinguish the link from others.

| Parameter | Usage                                                                                                                                                                                                                                      |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| campaign  | The name of the campaign.                                                                                                                                                                                                                  |
| source    | the specific channel where the link will be shared. E.g facebook, twitter, newsletter etc.                                                                                                                                                 |
| medium    | a higher level aggregate of the channel. E.g social, email, paid-ad                                                                                                                                                                        |
| content   | the name of the content.                                                                                                                                                              |
| term      | Usually used for cost-per-click ads targeted at specific search terms. Sometimes you might pair an image with different text or blog-posts with different headlines and see which performs better. Use this prameter to distinguish these if needed. |

![](http://i.imgur.com/OBx3pZX.png)

We want to link back to the main website so that goes in "Website URL" column. The current campaign is "Join the Future" so we enter that in the "Campaign" column. We create separate links for facebook and twitter in the "Source" column. By tagging with "social" in the "Medium" we will be able to make broader comparisons about how our campaign is performing across channel aggregates. We'll use the "Content" column to identify the particular piece of content. In this case I have called the image "believe-image". We could also use the "Term" column to do this but its optional and we don't need to. We now have two links in the final column to pair with our content and track how well it performs at directing visitors to our site:

`http://devacademy.co.nz/?utm_source=facebook&utm_medium=social&utm_campaign=join-the-future&utm_content=believe-image`

and 

`http://devacademy.co.nz/?utm_source=twitter&utm_medium=social&utm_campaign=join-the-future&utm_content=believe-image`

Buffer is automatically set up to shorten links with our bit.ly account. If you don't use buffer, sign into bit.ly with the DevAcademy twitter account and paste it in the top left side to make the link friendlier.

![](http://i.imgur.com/lzNbGWI.png)

Now we have our friendly link ready for tracking `http://bit.ly/1gQz0PE`. 

We can now embed it in a facebook post

![](http://i.imgur.com/FSjdeZI.png)


##Parameter Usage

Its important to keep the parameters consistent for Dev Academy we'll use the following for now:

| Parameter | Examples                                                                                                                                                                                                                  |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| campaign  | join-the-future                                                                                                                                                                                                        |
| source    | twitter, facebook, linkedin, newsletter                                                                                                                                                                                |
| medium    | social, email, paid-ad                                                                                                                                                                                                 |
| content   | name your content and link to it in the [spreadsheet](https://docs.google.com/spreadsheets/d/1UvPmI2jdDonCnUGiN-XkIMkCXdwExKJNBTM17U7QwFg/edit?userstoinvite=Simon.Tegg@enspiral.com&ts=56009a91&actionButton=1#gid=0) |
| term      | short keywords associated with the content eg. "learn-to-code"                                                                                                                                                         |



