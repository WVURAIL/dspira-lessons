# DSPIRA telescope lessons

How to build a horn radio telescope, set up its receiver and software, and detect hydrogen in the Milky Way.

**Who it is for:** classes, clubs and hobbyists who want to build or use a horn telescope. The parts cost a few hundred dollars, without the computer.

**Where to read it:** [Build a telescope](https://rail.wvu.edu/dspira/start/) puts the lessons in order. Come here to change one, or to add your own.

**Related:** the software in [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site) records the data, and [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site) has the design of the amplifier. The course and some classroom activities use these lessons.

John Makous, Howard Chun and Pranav Sanghavi wrote most of these lessons, from 2020 on.

## What is here

| Path | What it is |
| --- | --- |
| [_posts](_posts/) | The lessons, one file each |
| [pages](pages/) | The software, hardware and telescope kit guides |
| [assets/lessons](assets/lessons/) | Construction guides and setup handouts, as PDF and Word or PowerPoint |
| [lesson-examples/interferometry](lesson-examples/interferometry/) | The notebook of the correlation lesson, and the script that draws its figures |
| [_includes/assembly](_includes/assembly/) | Web versions of the horn, cradle and stand guides, made from the Word files |
| [images](images/) | Pictures, in one folder per topic |

## Which repository do you need?

Each part of the lab's telescope projects has a page on the website and a repository:

| You want to | On the website | Repository |
| --- | --- | --- |
| Teach a class with ready activities and worksheets | [For teachers](https://rail.wvu.edu/dspira/teach/) | [cra](https://github.com/WVURAIL/cra/tree/new-site) |
| Learn the subject, from signals to observations | [Course](https://rail.wvu.edu/dspira/course/) | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [Build a telescope](https://rail.wvu.edu/dspira/start/) | **This one** |
| Run the telescope software, or use its GNU Radio blocks | [Telescope software](https://rail.wvu.edu/dspira/software/) | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | [Amplifier](https://rail.wvu.edu/dspira/hardware/) | [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site) |
| Read what other telescope builders made and measured | [LightWork memos](https://rail.wvu.edu/lightwork/) | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [Pulsar search](https://rail.wvu.edu/dspira/research-examples/) | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.edu](https://rail.wvu.edu/) | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This picture](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they fit together.

## Two versions

- **`new-site`**, this branch, is the current version.
- **`main`** is the original site from 2020, online at [wvurail.org/dspira-lessons](https://wvurail.org/dspira-lessons/). Lesson plans, papers and other websites link to it, so it gets fixes only.

Never merge one into the other.

## Change something

1. Edit the file on this branch. For a pull request, choose `new-site` as the base; GitHub suggests `main`.
2. A check builds the whole website with your change.
3. After the merge, the page is online within a day.

You do not need a GitHub account for this. You can email a correction or a draft to rail@wvu.edu.

To work on your own computer, download only this branch:

```sh
git clone --branch new-site --single-branch https://github.com/WVURAIL/dspira-lessons.git
```

[The contributor guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) explains how to add a lesson.
[This page](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/README.md#preview-the-site) shows how to preview the website with your copy of this branch: add `--lessons` and the name of its folder.

## License

MIT, see [LICENSE](LICENSE).
