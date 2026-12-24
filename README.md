# DSPIRA telescope lessons

How to build a horn radio telescope, set up its receiver and software, and detect hydrogen in the Milky Way.

**Who it is for:** anyone who wants to build or use a horn telescope, such as a class, a club or a hobbyist. The parts cost several hundred dollars.

**Where to read it:** [rail.wvu.edu/dspira/start](https://rail.wvu.edu/dspira/start/#build) puts the lessons in order. Come here to change one, or to add your own.

John Makous, Howard Chun and Pranav Sanghavi wrote most of these lessons, from 2020 on.

## What is here

| Path | What it is |
| --- | --- |
| [_posts](_posts/) | The lessons, one file each |
| [pages](pages/) | The software, hardware and telescope kit guides |
| [assets/lessons](assets/lessons/) | Construction guides and setup handouts, as PDF and Word or PowerPoint |
| [lesson-examples/interferometry](lesson-examples/interferometry/) | The notebook and figures of the correlation lesson |
| [_includes/assembly](_includes/assembly/) | Web versions of the horn, cradle and stand guides, made from the Word files |
| [images](images/) | Pictures, in one folder per topic |

## Which repository do you need?

The lab's telescope projects are in eight repositories, one for each purpose:

| You want to | Repository |
| --- | --- |
| Teach a class with ready activities and worksheets | [cra](https://github.com/WVURAIL/cra/tree/new-site) |
| Take the whole course, from signals to observations | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | **This one** |
| Run the telescope software, or use its GNU Radio blocks | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site) |
| Read what other telescope builders made and measured | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This chart](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they are related.

## Two versions

- **`new-site`**, this branch, is the current version.
- **`main`** is the original site from 2020, online at [wvurail.org/dspira-lessons](https://wvurail.org/dspira-lessons/). Lesson plans, papers and other websites link to it, so it gets fixes only.

Never merge one into the other.

## Change something

1. Edit the file on this branch. For a pull request, choose `new-site` as the base; GitHub suggests `main`.
2. A check builds the whole website with your change.
3. After the merge, the page is online within a day.

You do not need GitHub for this. You can email a correction or a draft to rail@wvu.edu.

To work on your own computer, download only this branch:

```sh
git clone --branch new-site --single-branch https://github.com/WVURAIL/dspira-lessons.git
```

[The contributor guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) explains how to add a lesson.
[This page](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/README.md#preview-the-site) shows how to preview the website with your copy of this branch: add `--lessons` and the name of its folder.

## License

MIT, see [LICENSE](LICENSE).
