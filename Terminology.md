**There are many terms used throughout StoryProducer and it is useful to understand what each of these mean.**

## Workspace
> **Workspace** is the entire instance variable for the application. The **workspace** directly corresponds to the folder that StoryProducer is initialized in. This **workspace** directory contains the registration information in `registration.json` and each [Story](#Story). These [Stories](#Story) are stored in individual folders in the workspace folder in storage. Here is an example **workspace**:

```
. Workspace
├── registration.json
├── videos
│   ├── ProphetStory.mp4
│   ├── LostCoin.mp4
│   └── LostCoin.3gp
├── 033 Prophets Story
│   └── ...
└── 002 Lost Coin
    └── ...
```

## Story
> **Story** is the basis of the StoryProducer application. A **story** is a narrative that contains a set of [slides](#Slide). The composition of these [slides](#Slide) create a **story**. There are only two types of **stories**. [Image Stories](#Image-Story) and [Film Stories](#Film-Story). **Stories** are also stored inside of the [workspace](#Workspace). Each **story** has its own folder in the workspace. When the story is initialized in StoryProducer, StoryProducer creates a `project` folder and `story.json` file in that **stories** folder. The `story.json` file contains all the instance information for the **story**.
```
. Story
├── project
│   ├── story.json
│   └── ... [Audio Files]
└── ... (Image Files, Video Files, Text Files, etc.)
```

### Image Story
> An **image story** is a [Story](#Story) that is strictly composed of images. These images which can be any combination of photos, graphics, etc, are eventually turned into a slideshow overlaying the audio (generated from the [phases](#Phase)). The image story uses a [Ken Burns Effect](https://en.wikipedia.org/wiki/Ken_Burns_effect) to make the image appear to be moving. There are two formats for creating an image story: [XML Templates](#XML-Templates) and [Bloom Templates](#Bloom-Templates). 

### Film Story
> A **film story** is a [Story](#Story) that is strictly composed of video segments. It may appear that StoryProducer also uses images inside of a film story for things like credits, however, this is not true. These images are turned into videos as well during the video creation step. **Film stories** only allows the [XML Templates](#XML-Templates) format.

### Video
> A **video** is an exported (or created) Story. **Videos** are created from the Finalize phase and are the end result of a Story.

## Slide
> A **slide** is an arbitrarily defined section of the [Story](#Story). Slides are used to split up the [Story](#Story) work into smaller pieces called **slides**. During the video creation process each of the these slides are concatenated together to form the entire [Story](#Story). **slides** are defined in the `project.xml` and are assigned a specific duration. A [Story](#Story) has a specified number of **slides**. For [image stories](#Image-Story) each slide has a corresponding `.jpeg` and `.txt` files. For [film stories](#Film-Story) there are no extra files. Instead, the film story uses the `.mp4` file and plays the specific section in the video as defined by the `project.xml`.

## Phase
> A **phase** is a logical split separating different steps that the end user needs to make to complete a [Story](#Story). **Phases** are useful for application navigation and make the required steps for video creation much more clear. **Phases** are talked about more in depth in the wiki page.

## Templates
> **Templates** are synonymous with [stories](#Story). **Templates** may more commonly refer to the project structure of a [story](#Story) as well. There are two main types of **templates** [XML Templates](#XML-Templates) and [Bloom Templates](#Bloom-Templates).

### XML Templates
> **XML Templates** can be an [image story](#image-story) or [film story](#film-story). These templates use an XML file which holds information about the [slides](#slide) and their audio and image filenames and specs. This is accomplished using Microsoft's Photo Story (MSPhotoStoryProject in the XML).

### BLOOM Templates
> **BLOOM Templates** can solely be an [image story](#image-story). [BLOOM](https://bloomlibrary.org) is a file type created by SIL, essentially a compressed directory.

## Word Links
> **Word Links** (WL), (formerly referred to as KTT or Key Term Tracker), integrated into the 3.0.5 version of SP, is a feature which provides convenient hyperlinked access to key terms and names across all the stories by building a database of local language renderings. From the [Translate + Revise](https://github.com/sil-cs/StoryProducer/wiki/Phases#translate--revise) phase, **Word Links** are read in from a CSV file and mapped onto words, making each clickable. When clicked, a screen pops up showing the word with its meaning notes/definitions, related terms, and other language examples, with the option to record translations and playback other recordings.  To make the CSV file readable to the apk, a folder called **WordLinks** must be created in the root of the **SP Templates** Workspace folder on the phone.  Then the appropriate **Wordlinks xxx.csv** file must be placed in that **WordLinks **folder.  As users document with audio and text files how to say key words and names in their language via this tool, new word/name folders will be created in the WordLinks folders to host the generated audio and text files.  The CSV file is available from the Story Producer Team / Installers / Word Links.

## ROCC

## LWC / No LWC
LWC = Language of Wider Communication. (Another non-acronym term for this is "Gateway Language".) LWC may or may not be utilized in an animation or live action film as part of the graphics (e.g. Bible project explainer videos; Tetelestai teaching films)

## Translator

## Local Consultant

## Accuracy Checker