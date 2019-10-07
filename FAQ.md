# How can I load third-party JavaScript?

Currently, you can't. This is at the top of our backlog.

# Why do new Components not reflect the changes I've made in my Component Set?

You need to rebuild your Component Set with `bb components build`, or better yet, enable hot-reloading with `yarn dev`. This way you're serving code that include your changes. If this still doesn't work, disable/clear your browser cache.