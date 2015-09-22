
#Digital Marketing

We want more people to apply for Dev Academy and we want to understand how our marketing campaigns perform so that we can market more effectively.

Digital marketing campaigns involve distributing **content that the audience finds valuable** to build reputation and **content that links back to the devacademy.co.nz or the blog** to funnel more potential applicants to the site and through to successful application. 

Questions we might ask include:
 1. Do particlular kinds of content do a better job than others?
 2. Do particular channels (facebook, blogs, twitter, email etc) do a better job than others?
 3. [More advanced] What is the Return on Investment of marketing efforts in a particular channel? Should we cut some and focus on others?

## Organic vs Direct Marketing

By itself, Google Analytics can only give a loose answer to the above questions. We can track where visitors have arrived from but we do not know if this was *organic* -someone else shared a link to DevAcademy or if visitors came through our own efforts. Roughly, *organic visitors* reflect the general strength of the brand and word of mouth, while 

##UTM Markers

A solution is to add UTM parameters to every link that we share. These are automatically parsed by Analytics and allow us to filter and aggregate visitors by the campaign, the shared content, and the medium through which the link was shared.

## Example

Let's say we wish to share the following piece of content:

![](http://i.imgur.com/EFcHDuu.jpg)

Images work well on twitter and facebook. So we decide to share this image on both of these channels. Let's create a utm link to pair with our image using the [Dev Academy UTM Link Builder](https://docs.google.com/spreadsheets/d/1UvPmI2jdDonCnUGiN-XkIMkCXdwExKJNBTM17U7QwFg/edit?userstoinvite=Simon.Tegg@enspiral.com&ts=56009a91&actionButton=1#gid=0)

![](http://i.imgur.com/hNsGnWY.png)

To create a utm link we enter parameters to distinguish the link from other links distributed elsewhere

| Parameter | Usage                                                                                                                                                                                                                                      |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| campaign  | the name of the campaign. In this case "join-the-future"                                                                                                                                                                                   |
| source    | the specific channel where the link will be shared. E.g facebook, twitter, newsletter etc                                                                                                                                                  |
| medium    | a higher level aggregate of the channel. E.g social, email, paid-ad                                                                                                                                                                        |
| content   | the name of the content. In this case I have called the image "welcome"                                                                                                                                                                    |
| term      | Usually used for cost-per-click ads targeted at specific search terms. Sometimes you might pair an image with different text or blog-posts with different headlines and see which performs better. Use this prameter to distinguish these. |

