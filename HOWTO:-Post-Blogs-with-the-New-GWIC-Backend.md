Ensure that you have admin access. As of 8/21/2018, the people with admin access are:

- Becky Shanley
- Nam Tran
- Mariamawit Lisanu
- Randy Graves
- Ryan Steed
- Sarah Shavin

If you’d like to have an admin account, contact any of these people to be granted admin access or to find out your sign in info.

Go to http://dub.works/keystone to sign into your account. 
Once signed in, you should see an admin dashboard that looks like the picture below.

![Admin Dashboard](https://lh6.googleusercontent.com/kcFksS3CeWTrM0XZtNi5iVHGLesmUCuk31FyAliVfrhJYtXxdvsxwYysqPSBL87bsX8qn5gYkz12nO-pk8oQDhaCX5_U5BTc8lfCYVQIqDr_8rsWBVE5NlAGhGQCz2HllGMd24xn)

Blogs are saved under Posts. Currently, the only blog posts we have on the website are Randy Graves’ Outside the Box. If you’re submitting a blog post that isn’t Outside the Box, you’ll have to create a new “post category”, or tag on the website. This feature enables simple searching and filtering through the blog posts, which will be very helpful down the line when there are numerous blog posts. 

If creating a new tag:
1. Click on “post categories”
2. Click the green button “create new post category”
3. Enter the name of the tag your blog post will be under, and save changes (bottom left). Now you should be able to select this post category as an option when you create your blog post later.

Now, create your blog post. Back on the main admin dashboard, click on “posts”. On the top right, click the green button that says “create post”. You’ll only be prompted to enter a title at first. The title should be the title of the blog post. Enter the title and then click create.

After you create the post, you’ll be brought to a new page that looks like this:

![New Post Page](https://lh6.googleusercontent.com/9ON10Hbvl1RNT7cXEbFfmtzdJBKGk0io_CUKoyN-QlRz_4FzXRBY9Qn7IQbVsnht0ehXBPEXKpFONrhCga3VEv8ESfOkkuj2AmtN0zb_vHhpnQbNdB_yCHU_NgDlVpk-Kb4Y1d51)

This is where you’ll enter content for the blog post. **If you are copying a blog post from Microsoft Word**, make sure to select all and click "Clear Formatting".

## Adding Images
If you are trying to add a banner image, that can be easily done with the "Image" field in the new post window. Otherwise you will need to edit some HTML.

1. Click the </> source editor button
2. Find the paragraph where the image goes
3. Add the following code: `<img src="image url here" width="75%"/>`

To get a URL for an image, upload the image to Amazon S3. To do this, you need to log onto the GWIC AWS account and navigate to https://console.aws.amazon.com/s3/buckets/gwic-images/?region=us-east-1&tab=overview