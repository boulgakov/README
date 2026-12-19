> Translated from the [original Chinese README](/README.md). [Français](/fr/README.md)

README
===========================

This file tests and demonstrates the various Markdown syntax used for writing READMEs. GitHub's Markdown syntax extends standard Markdown and is called `GitHub Flavored Markdown`, or `GFM` for short. GFM is widely used on GitHub: besides README files, issues and wikis also support Markdown syntax.

****

|Author|果冻虾仁 (Guodong Xiaren)|
|---|---
|Zhihu|[![zhihu-shield]][zhihu]
|WeChat official account|编程往事 (Programming Past)


****
## Table of contents
* [Horizontal rules](#horizontal-rules)
* [Headings](#headings)
* [Text](#text)
    * Plain text
    * Single-line text
    * Multi-line text
    * Text highlighting
    * Line breaks
    * Italic
    * Bold
    * Strikethrough
* [Images](#images)
    * Images from the web
    * Images in a GitHub repository
* [Links](#links)
    * Text hyperlinks
        *  Link to external URLs
        *  Link to URLs in this repository
    *  Anchors
    * [Image links](#image-links)
* [Lists](#lists)
    * Unordered lists
    * Ordered lists
    * Task lists
* [Blockquotes](#blockquotes)
* [Syntax highlighting](#syntax-highlighting)
* [Tables](#tables)
* [Alerts](#alerts)
* [Emoji](#emoji)
* [Diff syntax](#diff-syntax)
* [Common HTML syntax](#common-html-syntax)
    * [Collapsible sections](#collapsible-sections)
    * [Centering](#centering)
* [Other](#other)
    * [Badges](#badges)
    * [Star history](#star-history)

### Horizontal rules
-----------
***, ---, and ___ can display a horizontal rule

***
---
___



## Headings
```
# First-level heading
## Second-level heading
### Third-level heading
#### Fourth-level heading
##### Fifth-level heading
###### Sixth-level heading
```
The result is as follows:

# First-level heading
## Second-level heading
### Third-level heading
#### Fourth-level heading
##### Fifth-level heading
###### Sixth-level heading


## Text
### Plain text
This is a plain paragraph of text.
### Single-line text
    Hello, everyone! I am Guodong Xiaren (果冻虾仁).
Add one tab or four spaces at the start of a line.
### Text blocks
#### Syntax 1
Add one tab or four spaces at the start of several consecutive lines of text.

    Welcome
    Glad to see you
    Good morning, good afternoon, good evening, good night

#### Syntax 2
Use a pair of triple backticks:
```
Welcome
I am a C++ programmer
You can find me on Zhihu, CSDN, and Jianshu by searching for "果冻虾仁 (Guodong Xiaren)"
```
This syntax can also provide syntax highlighting; see [Syntax highlighting](#syntax-highlighting)
### Text highlighting
Text highlighting highlights part of the text within a line. Wrap that text in a pair of backticks.
Syntax:
```
`linux` `network programming` `socket` `epoll`
```
Result: `linux` `network programming` `socket` `epoll`

It also works well as tags for an article.
#### Line breaks
Pressing Enter alone does not start a new line,
but you can add two spaces at the end of the previous line,
and the next line will then start on a new line.

Or simply leave a blank line between the two lines of text.

This also produces a line break, but the line spacing is a bit large.
#### Italic, bold, and strikethrough

|Syntax|Result|
|----|-----|
|`*italic 1*`|*italic 1*|
|`_italic 2_`| _italic 2_|
|`**bold 1**`|**bold 1**|
|`__bold 2__`|__bold 2__|
|`This is a ~~strikethrough~~`|This is a ~~strikethrough~~|
|`***bold italic 1***`|***bold italic 1***|
|`___bold italic 2___`|___bold italic 2___|
|`***~~bold italic strikethrough 1~~***`|***~~bold italic strikethrough 1~~***|
|`~~***bold italic strikethrough 2***~~`|~~***bold italic strikethrough 2***~~|

    Italic, bold, and strikethrough can be combined

## Images
Basic format:
```
![alt](URL title)
```
alt and title correspond to the alt and title attributes in HTML (both are optional):
- alt is the alternative text shown when the image fails to load
- title is the text shown when the mouse hovers over the image (note that it must be enclosed in quotes)

URL is the image address. To reference an image in this repository, just use a **relative path**. To reference an image in another GitHub repository, pay attention to the format: `repo-address/raw/branch-name/image-path`, for example:
```
https://github.com/guodongxiaren/ImageCache/raw/master/Logo/foryou.gif
```

|#|Syntax|Result|
|---|---|----
|1|`![baidu](http://www.baidu.com/img/bdlogo.gif "Baidu logo")`|![baidu](http://www.baidu.com/img/bdlogo.gif "Baidu logo")
|2|`![][code-past]`|![][code-past]

Note that example 2 uses the **URL identifier** form, which is explained in the [Links](#links) section.
>The definition of code-past is at the end of the document:
```
[code-past]:/img/codepast-logo.jpg "WeChat official account: 编程往事 (Programming Past)"
```

## Links
### Links to external URLs

|#|Syntax|Result|
|---|----|-----|
|1|`[My blog](http://blog.csdn.net/guodongxiaren "Hover text")`|[My blog](http://blog.csdn.net/guodongxiaren "Hover text")|
|2|`[My Zhihu][zhihu] `|[My Zhihu][zhihu] |

Syntax 2 consists of two parts:
- The first part uses two pairs of square brackets. The identifier inside [ ] (here, zhihu) can be any combination of digits, letters, and so on. It just has to match the identifier in the definition (**let's call it a "URL identifier" for now**).
- The second part specifies the actual URL.

>URL identifiers allow reuse. Typically, all URL identifiers in a document are placed at the end of the article, which keeps the text clean. Besides keeping things clean, they also enable reuse: if you want to use the same link in several places, you use the identifier in the text and define the actual URL only once at the bottom, much like a variable in a programming language.
>>"URL identifier" is a name I came up with myself, and I'm not sure it's accurate. (Awkward...)

### Links to URLs in this repository

|Syntax|Result|
|----|-----|
|`[My profile](/en/example/profile.md)`|[My profile](/en/example/profile.md)|
|`[example](./example)`|[example](./example)|

### Image links
Adding a link to an image is essentially combining the image syntax with the regular link syntax. In a regular link, the text inside [ ] is the link text to display, while in an image link, what goes inside [ ] is the image to display.
You can certainly combine the two syntaxes directly, but it is quite verbose. For that reason, we can use the URL identifier form instead.

|#|Syntax|Result|
|---|----|:---:|
|1|`[![weibo-logo]](http://weibo.com/linpiaochen)`|[![weibo-logo]](http://weibo.com/linpiaochen)|
|2|`[![](/img/zhihu.png "My Zhihu, feel free to follow")][zhihu]`|[![](/img/zhihu.png "My Zhihu, feel free to follow")][zhihu]|
|3|`[![csdn-logo]][csdn]`|[![csdn-logo]][csdn]|

Because both images and links support the URL identifier form, image links can also be very concise (see example 3).
Note that the text shown on hover is now the image's title, not the link's own title.
> All URL identifiers in this document are placed at the end

### Anchors
In fact, every heading is an anchor, similar to HTML anchors (`#`). For example:

|Syntax|Result|
|---|---|
|`[Back to top](#readme)`|[Back to top](#readme)|

However, note that all English letters in headings are converted to **lowercase**.
> GitHub used to have poor support for Chinese, so Chinese headings could not be correctly recognized as anchors. Now that is no longer a problem!

## Lists
### Unordered lists
#### Syntax
```
* Nickname: Guodong Xiaren (果冻虾仁)
- Alias: Old Wang Next Door
* English name: Jelly
```
#### Result
* Nickname: Guodong Xiaren (果冻虾仁)
- Alias: Old Wang Next Door
* English name: Jelly

### Nested unordered lists
#### Syntax
```
* Programming languages
    * Scripting languages
        * Python
```
#### Result
* Programming languages
    * Scripting languages
        * Python

### Top-level ordered lists
#### Syntax
It is simply a number followed by a period and a space. It may not look obvious, though.
```
The three basic features of object-oriented programming:

1. Encapsulation
2. Inheritance
3. Polymorphism
```

#### Result
The three basic features of object-oriented programming:

1. Encapsulation
2. Inheritance
3. Polymorphism


### Nested ordered lists
Like unordered lists, ordered lists can also be nested.
#### Syntax
```
1. This is a first-level ordered list; the number 1 is still 1
   1. This is a second-level ordered list; the Arabic numerals are displayed as Roman numerals
      1. This is a third-level ordered list; the numbers are displayed as English letters
```

#### Result

1. This is a first-level ordered list; the number 1 is still 1
   1. This is a second-level ordered list; the Arabic numerals are displayed as Roman numerals
      1. This is a third-level ordered list; the numbers are displayed as English letters


### Task lists
#### Syntax
```
- [x] Requirements analysis
- [x] System design
- [x] Detailed design
- [ ] Coding
- [ ] Testing
- [ ] Delivery
```
#### Result

- [x] Requirements analysis
- [x] System design
- [x] Detailed design
- [ ] Coding
- [ ] Testing
- [ ] Delivery

You can use this feature to track the completion status of each task in a project.
> Tip:
>> In a GitHub **issue**, you can click the checkboxes to check or uncheck them in real time, without editing the original issue text.

## Blockquotes

### Commonly used for quoting text
#### Excerpt from *Computer Systems: A Programmer's Perspective*, p. 27
Surprisingly, people become very emotional about which byte order is the right one. In fact, the terms “little endian” and “big endian” come from Jonathan Swift's *Gulliver's Travels*, in which two factions at war could not agree on which end to crack a soft-boiled egg. The debate therefore turned into one about social politics. As long as you choose one convention and consistently adhere to it, the choice of byte order is in fact arbitrary.
> **The origin of “endian”**
Here is Jonathan Swift's 1726 account of the history of the big-endian versus little-endian dispute:
“……What I am about to tell you is that Lilliput and Blefuscu, these two great powers, have been locked in bitter war for the past thirty-six months. The war began over the following cause: we all held that, before eating eggs, the original method was to break the larger end of the egg. But the present emperor's grandfather, as a boy, happened to cut one of his fingers while breaking an egg in the ancient manner. His father, then the emperor, therefore issued an edict ordering all subjects to break the smaller end when eating eggs, on pain of severe punishment for disobedience.”

### Nested blockquotes
#### Syntax
```
> Data structures
>> Trees
>>> Binary trees
>>>> Balanced binary trees
>>>>> Full binary trees
```
#### Result
> Data structures
>> Trees
>>> Binary trees
>>>> Balanced binary trees
>>>>> Full binary trees

## Syntax highlighting

### Syntax
Add the name of the programming language right after the three backticks, start the code on a new line, and end with three backticks on the last line.

### Result
```Java
public static void main(String[]args){} //Java
```
```c
int main(int argc, char *argv[]) //C
```
```Bash
echo "hello GitHub" #Bash
```
```javascript
document.getElementById("myH1").innerHTML="Welcome to my Homepage"; //javascipt
```
```cpp
string &operator+(const string& A,const string& B) //cpp
```
## Tables
Basic syntax:
```
| Header 1  | Header 2|
| ---------- | -----------|
| Cell   | Cell   |
| Cell   | Cell   |
```

| Header 1  | Header 2|
| ---------- | -----------|
| Cell   | Cell   |
| Cell   | Cell   |

Compact syntax:
```
Header 1  | Header 2|
--------- | --------|
Cell  | Cell |
Cell  | Cell |
```
Header 1  | Header 2|
--------- | --------|
Cell  | Cell |
Cell  | Cell |


### Alignment
You can specify the alignment of table columns.
```
| Left | Center  | Right |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |
```


| Left | Center  | Right |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |

### Combining with other syntax
Table cells can be combined with most other GFM syntax, for example:
#### Using strikethrough, italic, and other text effects

| Name | Description |
| ------------- | ----------- |
| Help      | ~~Display the~~ help window.|
| Close     | _Closes_ a window     |

#### Embedding images (links) in tables
In fact, the examples of image display and image links earlier were put in tables for clarity.

| Image | Description |
| ---- | ---- |
|![baidu][baidu-logo] | Baidu|

## Alerts
```
> [!NOTE]
> This is an informational message

> [!TIP]
> This is a tip

> [!IMPORTANT]
> This is important information

> [!WARNING]
> This is a warning message

> [!CAUTION]
> This is a danger warning
```
The result is as follows:
> [!NOTE]
> This is an informational message

> [!TIP]
> This is a tip

> [!IMPORTANT]
> This is important information

> [!WARNING]
> This is a warning message

> [!CAUTION]
> This is a danger warning

## Emoji
GitHub's Markdown syntax supports emoji. Typing different shortcodes (strings wrapped in two colons) displays different emoji.

For example, `:blush:` displays as :blush:.

To look up the shortcode for each emoji, you can check the official GitHub page at [http://www.emoji-cheat-sheet.com](http://www.emoji-cheat-sheet.com).

But that page is **painfully slow** to open every time... So I compiled the emoji into this repo, and you can view them directly here: [emoji](./emoji.md).

## Diff syntax
Version control systems all need a diff feature, which shows the additions and deletions in a file's content.
GFM can display diff output: green indicates additions and red indicates deletions.
#### Syntax
The syntax is similar to syntax highlighting, except that you write diff after the three backticks,
and within the content, lines starting with `+ ` denote additions and lines starting with `- ` denote deletions.
There are also `!` and `#` syntaxes.

#### Result

```diff
+ At leisure, the osmanthus flowers fall,
- In the quiet night, the spring mountain is empty.
! The moonrise startles the mountain birds,
# Now and then they sing within the spring ravine.
```
## Common HTML syntax
Markdown supports HTML syntax. Although heavy use of HTML is discouraged, since that defeats the purpose of Markdown, some HTML syntax is a good complement when writing READMEs.
### Collapsible sections
```
<details>
<summary>Linux environment</summary>

##### Compilation
xxxx

##### Installation
xxxx
</details>
```
<details>
<summary>Linux environment</summary>

##### Compilation
xxxx

##### Installation
xxxx

</details>

### Centering

Centering is used in many places. For example, the following content centers a table on the page:

```
<div align="center">

| Header 1  | Header 2|
| ---------- | -----------|
| Cell   | Cell   |
| Cell   | Cell   |

</div>
```

<div align="center">

| Header 1  | Header 2|
| ---------- | -----------|
| Cell   | Cell   |
| Cell   | Cell   |

</div>

Any other syntax that needs to be centered can also be placed inside it.

## Other
Here are some components that are not Markdown syntax but are very useful in README files.
### Badges
The first choice for creating badges is [shields.io](https://shields.io/)  Explore the official site for the detailed syntax.

![LICENSE](https://img.shields.io/badge/license-MIT-green)
![Author](https://img.shields.io/badge/Author-guodongxiaren-blue.svg)
![zhihu-shield]

Some third-party platforms also provide convenient badges, such as Gitter:

[![Join the chat at https://gitter.im/guodongxiaren/README](https://badges.gitter.im/guodongxiaren/README.svg)](https://gitter.im/guodongxiaren/README?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

### Star history
You can use this website to create a star history chart: [star-history.com](https://star-history.com/)
```
[![Star History Chart](https://api.star-history.com/svg?repos=guodongxiaren/README&type=Date)](https://star-history.com/#guodongxiaren/README&Date)
```
The rendered result of this code is as follows:

[![Star History Chart](https://api.star-history.com/svg?repos=guodongxiaren/README&type=Date)](https://star-history.com/#guodongxiaren/README&Date)


--------------------------------
[csdn]:http://blog.csdn.net/guodongxiaren "My blog"
[zhihu]:https://www.zhihu.com/people/guodongxiaren "My Zhihu, feel free to follow"
[weibo]:http://weibo.com/linpiaochen
[baidu-logo]:http://www.baidu.com/img/bdlogo.gif "Baidu logo"
[weibo-logo]:/img/weibo.png "Click the image to visit my Weibo"
[csdn-logo]:/img/csdn.png "My CSDN blog"
[code-past]:/img/codepast-logo.jpg "WeChat official account: 编程往事 (Programming Past)"
[zhihu-shield]:https://img.shields.io/badge/dynamic/json?color=0084ff&logo=zhihu&label=%E6%9E%9C%E5%86%BB%E8%99%BE%E4%BB%81&query=%24.data.totalSubs&url=https%3A%2F%2Fapi.spencerwoo.com%2Fsubstats%2F%3Fsource%3Dzhihu%26queryKey%3Dguodongxiaren
