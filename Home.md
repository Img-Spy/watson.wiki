# Watson

**Table of contents:**
- [Watson](#watson)
  - [What is Watson?](#what-is-watson)
  - [What does Watson?](#what-does-watson)
  - [May I develop my own plugin?](#may-i-develop-my-own-plugin)

## What is Watson?
Watson is an open-source digital-forensics software able to support advanced cross-source analysis of digital evidence. Other programs are very focused on solving a specific problem or gathering a concrete type of artifact. Watson includes an easy way to incorporate add plugins, which eases the incorporation of new functionalities to process different data sources.

## What does Watson?

Watson does what its plugins do. By default, it comes with three plugins: **Explorer**, **Timeline** and **Search**. With those plugins it can perform a complete computer forensics analysis using *The SleuthKit*.

**Explorer** is able to list the partitions of a disk image, compute its hash, and list the files contained in a partition without modifying any single bit of the image. This last functionality allows to preserve the chain of custody while analysing the source.

Timelines are a way to easily identify the user activity. Using this information, investigators can check which files were modified, created, accessed or even deleted when the fraudulent activity was performed. **Timeline** is a plugin that generates timelines from a disk image.

Finally, **Search** is an application that looks for a specific string inside a disk image. It will identify with was the file containing this string and its place inside the file (character number).

## May I develop my own plugin?

For sure! You can find interesting information in the [plugins section](./plugins).
