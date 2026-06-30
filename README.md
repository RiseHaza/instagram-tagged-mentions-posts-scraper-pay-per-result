[Instagram Tagged Mentions Posts Scraper Pay Per Result](https://apify.com/powerful_bachelor/instagram-tagged-mentions-posts-scraper-pay-per-result?fpr=data)

[![Instagram Tagged & Mentions Posts Scraper PPR](https://apify.com/actor-badge?actor=powerful_bachelor/instagram-tagged-mentions-posts-scraper-pay-per-result)](https://apify.com/actor-badge?actor=powerful_bachelor/instagram-tagged-mentions-posts-scraper-pay-per-result)

# 📸 Instagram Tagged & Mentions Posts Scraper

Instagram Tagged & Mentions Posts Scraper allows you to scrape posts in which a specific user is tagged or mentioned. Just enter one or more Instagram usernames, and you can extract and download all relevant posts in Excel, HTML, XML, CSV, or JSON to use in reports, data visualizations, spreadsheets, and other applications.

## 🤔 Why scrape Instagram tagged and mentions posts?

Instagram tagged and mentions posts data can provide valuable insights for:

- 📊 Improving market research
- 🎯 Optimizing your marketing and PR
- 💬 Conducting sentiment analysis
- 📈 Understanding audience engagement
- 🤖 Training your AI models
- 📰 Monitoring fake news

## 🚀 Main Features

Instagram Tagged & Mentions Posts Scraper is packed with powerful features to help you extract valuable data:

- **Post Caption**: Extract detailed captions from each post.
- **Video URL**: Retrieve URLs for any video content included in the posts.
- **Comments Count**: Get the number of comments for each post.
- **Like Count**: See how many likes each post has received.
- **Video View Count**: View count metrics for video posts.
- **Post Date**: The date when the post was published.
- **Tagged Users**: Identify which users are tagged in the posts.
- **Is Paid Partnership**: Identify posts that are part of paid partnerships, essential for marketers to analyze sponsored content.
- **Is Affiliate**: Determine if posts are affiliated, helping marketers track and evaluate affiliate marketing efforts.
- **Is Ad**: Identify posts that are ads, which is crucial for ad performance analysis.
- **Sponsor Users**: Identify users who are sponsors in the posts, which is important for influencer marketing and sponsorship analysis.

## 🛠️ How to scrape Instagram tagged and mentions posts

Instagram Tagged & Mentions Posts Scraper is designed to be fast and easy to use, with minimal parameters or settings. Just follow these steps:

1. 🔑 Create a free Apify account.
2. 🔍 Open Instagram Tagged & Mentions Posts Scraper.
3. ✏️ Add one or more Instagram usernames to scrape.
4. 🚀 Click "Save & Start" and wait for the datasets to be extracted.
5. 💾 Download your data in JSON, XML, CSV, Excel, or HTML.

## 📈 How many results can you scrape with Instagram Tagged & Mentions Posts Scraper?

Instagram Tagged & Mentions Posts Scraper can return thousands of results on average, depending on the number of posts available and other factors. The best way to know for sure for your particular use case is to run a test scrape.

## ⚖️ Is it legal to scrape personal data?

Our Instagram scrapers are ethical and do not extract any private user data, such as email addresses, gender, or location. They only extract what the user has chosen to share publicly. However, be aware that your results could contain personal data protected by regulations like GDPR. Do not scrape personal data unless you have a legitimate reason.

## 📝 Input parameters

There are just two fields to fill out: an Instagram username (one or multiple) and the number of results you'd like to receive.

### Example input:

```
{
  "usernames": ["google"],
  "maxResults": 15
}
```

## Output example

Each item will be a separate entry in the dataset. You can view the extracted data as an overview table or see all fields in different formats. Export them from the platform onto your computer or integrate with other apps directly.

```
{
  "post_id": "2961256612645547454",
  "short_code": "CkYfzMlg62-",
  "is_affiliate": false,
  "is_paid_partnership": false,
  "is_ad": false,
  "like_count": 4472,
  "comment_count": 74,
  "video_view_count": 55243,
  "video_play_count": 166947,
  "post_date": "2022-10-31T15:16:36.000Z",
  "display_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-15/313500202_152226813840013_1547889424010421891_n.jpg?stp=dst-jpg_e15&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=101&_nc_ohc=VTRVgW5lK14Q7kNvgHPXGfk&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYCIlTqjcf8l-hm7zOnv471-kFiJ4O6Neo_2fbzKM12BGA&oe=66677716&_nc_sid=cf751b",
  "alt": null,
  "caption": "Creep out your friends this Halloween with our frightening Art Filters that will transform your selfies and videos into scary artworks, including:\n\n🟠\"Head of a Skeleton with a Burning Cigarette\" #VincentvanGogh @vangoghmuseum\n\n🟠\"The Ghost of a Flea\" #WilliamBlake @tate\n\n🟠\"Monk Talking to an Old Woman\" #FranciscoGoya @princetonu_artmuseum\n\n🟠\"A Clown\" #GeorgeLuks @mfaboston \n\n🟠“Self-Portrait with Magic Scene” #PietervanLaer @theleidencollection\n\n Try it out in the @GoogleArtsCulture app and tag us to share your results!",
  "video_duration": 29.433,
  "video_url": "https://instagram.fblr23-1.fna.fbcdn.net/o1/v/t16/f1/m82/0045DDBA973F13BC81CE3F217584AA91_video_dashinit.mp4?efg=eyJxZV9ncm91cHMiOiJbXCJpZ193ZWJfZGVsaXZlcnlfdnRzX290ZlwiXSIsInZlbmNvZGVfdGFnIjoidnRzX3ZvZF91cmxnZW4uY2xpcHMuYzIuNzIwLmJhc2VsaW5lIn0&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=108&vs=1056839198295378_3055029588&_nc_vs=HBksFQIYT2lnX3hwdl9yZWVsc19wZXJtYW5lbnRfcHJvZC8wMDQ1RERCQTk3M0YxM0JDODFDRTNGMjE3NTg0QUE5MV92aWRlb19kYXNoaW5pdC5tcDQVAALIAQAVAhg6cGFzc3Rocm91Z2hfZXZlcnN0b3JlL0dLNnBzQktxbmRLR2t1SUJBRmxHZ1BiOU1STWRicV9FQUFBRhUCAsgBACgAGAAbABUAACbU8cXkw9%2FhPxUCKAJDMywXQD1u2RaHKwIYEmRhc2hfYmFzZWxpbmVfMV92MREAdf4HAA%3D%3D&_nc_rid=cfe6a1e347&ccb=9-4&oh=00_AYAEc1a6FSIGepuPfQi7n8y4ROpMLm-lhNbKN5adF_Scdg&oe=66674EAB&_nc_sid=cf751b",
  "sponsor_user": [],
  "owner": {
    "id": "2208713638",
    "username": "googleartsculture",
    "is_verified": true,
    "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/300011255_153988863951142_6471321265901936516_n.jpg?stp=dst-jpg_s150x150&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=1&_nc_ohc=XjsxZXFI44UQ7kNvgGf0N0Q&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYBj7eZa5F0BxcKYhF6IdgXjHupsZHIAHxcxH0XmxUgzUA&oe=666B68DA&_nc_sid=cf751b",
    "blocked_by_viewer": false,
    "restricted_by_viewer": null,
    "followed_by_viewer": false,
    "full_name": "Google Arts & Culture",
    "has_blocked_viewer": false,
    "is_embeds_disabled": false,
    "is_private": false,
    "is_unpublished": false,
    "requested_by_viewer": false,
    "pass_tiering_recommendation": true,
    "edge_owner_to_timeline_media": {
      "count": 2759
    },
    "edge_followed_by": {
      "count": 535432
    }
  },
  "latest_comments": [
    {
      "id": "18049629001633346",
      "text": "No son botas 👢 @burberry",
      "created_at": 1714682464,
      "did_report_as_spam": false,
      "owner": {
        "id": "64666754288",
        "is_verified": false,
        "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/436208142_3732396010326713_3602312763254733664_n.jpg?stp=dst-jpg_s150x150&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=105&_nc_ohc=ykKcDa5t4QUQ7kNvgEnU6Bb&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYBV_11IvKeOxsFbH-uOJaB4CgbzW0GiP1yPAKrQ5JQoBg&oe=666B6EE5&_nc_sid=cf751b",
        "username": "eternitat.amb.la.mar"
      },
      "viewer_has_liked": false,
      "edge_liked_by": {
        "count": 0
      },
      "is_restricted_pending": false,
      "edge_threaded_comments": {
        "count": 0,
        "page_info": {
          "has_next_page": false,
          "end_cursor": null
        },
        "edges": []
      }
    }...
  ]...
}
```

## 🚀 Unlock Valuable Insights

Instagram Tagged & Mentions Posts Scraper is an essential tool for extracting and analyzing Instagram data. Whether you're looking to gain insights for market research, conduct sentiment analysis, or understand audience engagement, this scraper offers a comprehensive and efficient solution. If you have any feedback or run into issues, please don't hesitate to reach out through the Actor’s Issues tab in the Apify Console. Happy scraping! 🎉