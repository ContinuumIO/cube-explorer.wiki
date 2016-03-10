# 2016-03-08

Attendees: Mark (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

1. Travis CI is nearly set up; see PR
    * Nose tests running
    * Coverage via Coveralls
    * Build fails for Python 3.5 due to issue with Iris
    * [ ] **ACTION Jean-Luc and Mark:** follow up on Gitter to resolve issue
2. Iris PR from Philipp has been merged, JupyterHub updated with latest
3. Building on the three proposals in https://github.com/ContinuumIO/cube-explorer/wiki/Relationship-between-libraries ,
the Continuum team has worked out a fourth way that seems the most feasible: allow cubes to be just another data storage format, supported just as well as others (Pandas dataframes, etc.). This will allow cubes to be used in any HoloViews element where that makes sense, with no additional custom coding except when support for projections is required. Geo/cartopy-specific Elements can be added for plots that require such projection support, and only the projection-related code will need to be specified in their implementation.  We agreed to move forward with this implementation.
    * [ ] **ACTION Philipp:** Mine proposals 1-3 for any functionality that will not be addressed by proposal 4, filing issues describing each item so that we can decide whether to address it later.
4. Meanwhile, we should work out a complete story of how a geographic data user would use this approach.  We agreed that there are three "modes" that a notebook could support:
   - Mode 1. A standard notebook, where users are expected to edit code cells to get things done
   - Mode 2. A notebook with widgets, such that a certain set of common operations can be performed on data without editing the code, but access to the code cells remains available for anyone who wants to, and
   - Mode 3. What looks like a normal web page, with widgets and no code, where users can only do the specific manipulations provided to them.
   The idea is that one first develops proofs of concept in mode 1, then makes common tasks easier to do with a click for mode 2, and eventually (or for some users) access to the code is no longer needed or desirable.  We'll work out an example of this approach in parallel with the underlying library development
5. Mark added issue #9 to repo that shows user story of data explorer starting with data files
    * [ ] **ACTION Met:** make the corresponding data available, whether online or via a USB stick through the mail
    * [x] **ACTION Ryan:** Check with IT about secure FTP server for Mark to pass us more data
6. Deliverables: We should be working towards both having a good set of example stories and associated notebooks in modes 1-3, along with a usable underlying library, by April [early or late April]?
7. Previous action item review:
    * Need to finish Travis setup (still need to add flake8); Jean-Luc to submit PR to Met Office and the Met will need to approve it
    * Still need to add documentation
    * Decide on naming issues, at least provisionally, so that the open PR can be applied


# 2016-03-01

Attendees: Mark, Philip (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

Additional agenda item: Mark wants to talk about extending the user stories and having multiple inputs

1. Review action items
    * Resurrecting the original notebook no longer relevant; should consider done
    * Setting up Travis will occur as soon as permission granted; Continuum has authority only to set up on our fork
    * [ ] **ACTION Met:** Provide Continuum permission to set up Travis and edit Wiki for main repository
    * [x] **ACTION Continuum:** Investigate checkboxes in Wiki
    * [x] **ACTION Continuum:** Investigate Github's template support for PRs -- can we use this for a user story template? Met agrees this is worth investigating.  [Jim/Jean-Luc: On investigation, there's only one template for all PRs or all issues; not clear how to have one just for user stories]

2. Jean-Luc update around testing
    * Need to add a travis.yml
    * Added a PR to main repository rather than against Continuum's repo as intended
    * Options: test only on main repo, or also on Continuum fork
    * [x] **ACTION Continuum:** Jean-Luc and Philipp to decide best way to set up testing

3. Philipp update around proposal document
    * Summarized the document <https://github.com/ContinuumIO/cube-explorer/wiki/Relationship-between-libraries> that he created about how the various libraries relate to each other
    * Discussion around how to reliably locate latitude and longitude axes, given that they can have different names
        * Answer from the Met: once it's clearly geo data, can simply ask for the x or y axes, as in `cube.coords(axis='x')`
        * [x] **ACTION Met:** Provide further guidance to Continuum around this issue if needed
    * Agreement that proposal 1 makes sense and represents what's been done in Philipp's current PR <https://github.com/CubeBrowser/cube-explorer/pull/5_>
    * [x] **ACTION Met**: Look at the proposal document and get back to Continuum with feedback
    * [x] **ACTION Continuum:** Philipp to add proposal 3, listing option to make cubes automatically display themselves using rich display types just as HoloViews objects do, in cases where that's feasible

4. New requests from Mark
    * Wants to start thinking about combining data multiple cubes at once into layouts and overlays
    * [x] **ACTION Mark:** Give Continuum a richer set of data for examples, allowing combination of cubes
    * Will need to describe multiple collections going together and how the figure should look (i.e. axes, data overlays, etc.)
    * Mark described a use case for colocation of data
    * Mark emphasizes that it's OK if we don't have a clever answer for every new use case, as long as we can clearly warn when things are being combined in unsupported ways

5. Misc
* [x] **ACTION Ryan:** Set up a phone-in solution alongside Hangouts for cases where there are technical difficulties
* [x] **ACTION Met:** Provide notes and proposals for naming conventions


# 2016-02-23

Neil joined call, Mark brought him up to speed

Jim went over action items and status updates:

1. Jean-Luc finished JupyterHub setup and has whitelist approach, just need access
    * Jean-Luc suggests using JupyterHub to show via screen share for weekly meetings, so that people can then easily try out *whatever has been demoed
    * Anaconda cloud at some point in next few months is expected to have live notebook support, so the JupyterHub solution may be temporary
    * Mark excited to get things “spread out” and get a lot of collaborators involved
    * There is a short README in share/ on JupyterHub server explaining how to share notebooks
1. Philipp submitted PR for proposal on how to structure things in general, how to wrap Iris cubes, and demonstrated this
    * Prototype notebook from last week contained code and examples interleaved
    * Had a dependency on a PR in HoloViews which has now been merged
    * Still has a dependency on a PR in Iris - not yet merged
    * This PR has holocube package (moved code from notebook) and notebook
        * Has questions that need discussion
    * Most of this week’s work was cleaning things up
    * Question around map tile display re. cartopy coordinate systems
        * Jim suggests we have entire object that contains the points be associated with a cartopy coordinate system object, rather than suggesting people pass points and coordinate separately to the Points object
        * Mark: Be careful about defaulting to coordinate systems, can lead to problems - should always require a coordinate system to accompany the data
    * Question: Can we detect order for latitude/longitude in a cube?
    * Using ‘groupby’ option to pull out realization and time so you can use slider to move in those dimensions
    * Current issues (listed in bottom of notebook)
        * Setting extents
        * Axes labels
        * Titles
        * Formatted dates
    * Demonstrated embed vs. live mode (also have full dynamic map mode, a 3rd option, but may not be required here since the Iris already handles data lazily)
    * Discussed focusing on things that don’t work well in Iris cubes - leveraging HoloViews for this
    * No strong thoughts around naming conventions for package - just make it easy to import (i.e. no spaces, hyphens, …)
    * Proposed to change GeoImage and GeoPoint to <geo package>.Image and <geo package>.Point

Next steps:

1. Mark: keep API interface as simple as possible (knock out some small things we know we want now, but don’t add a bunch to HoloViews interface)
    * Slicing, selection, aggregation
    * Use Wiki to show relations between Iris and HoloViews and recommendations for what to use
1. Put action items and notes in shareable place for all to see
1. [x] **ACTION Philipp:** continue documenting code and notebook
1. [ ] **ACTION Jean-Luc:** Jean-Luc brought up that there is no documentation yet about how to add a new HoloViews element
    * Create documentation on HoloViews website around general element
    * Create documentation on Cube Explorer  for geo-specific element example that points to HoloViews documentation
1. [x] **ACTION Jim:** Check with Met Office about posting meeting minutes to repository Wiki



# 2016-02-16

Met Office: Mark, Philip, +? 

Continuum: Jean-Luc, Philipp, Jim, Ryan

1. After getting word that the Enterprise Notebook trial VM would be unsuitable due to lack of multiuser support, agreed that Continuum would set up a shared JupyterHub server, running on a cloud instance at up to $80/mo.

1. Philipp showed a prototype demonstrating Cartopy projections in HoloViews for the initial surface-temperature user story, but the coding interface is awkward at present.  We should be able to have something that works more transparently and easily than the current approach of explicitly pulling out a series of slices in user-level code, but it was not yet clear which limitations were inherent and which were merely to-do items.  We'll need more information to be able to decide whether to go forward with a particular way of wrapping the data.  

    * Mark suggested that for large data sets, we should put plotting call in a loop, each 2D slice is a cube, visualize it, then throw away each such cube after you’ve used it.  This approach is a close match to how DynamicMaps work, when cache is set to zero.

    * For reference, "realization" in the user story refers to a different possible forecast, e.g. based on differing random seeds in a model.

1. Philipp will raise a PR for an issue with Iris -- iris.plot.contourf() - does not allow passing in axis handle, which is required for it to fit in with the HoloViews approach (and in general, for people to be able to combine Iris plots with their own plotting elements).

1. Question from Jim: could e.g. the choice of projection be a dimension in the plot, to provide selection of projection type via a widget? Answer from Philipp: not easily; entire figure needs to be re-rendered when the projection changes, which normally requires re-running the cell.  Answer from Mark: unlikely use case; no problem if it's difficult.

1. All agreed to ignore the possible xarray (formerly xray) interface for now, focusing on Iris and numpy n-D gridded data formats, but we may revisit that eventually and extend to include xarray.


## Actions:

1. [x] **ACTION Jean-Luc:** Set up AWS instance and install JupyterHub, with assistance from Ryan.

1. [x] **ACTION Philipp:** Make a PR with commentary around his work on first user story, laying out options for data access, for Met Office feedback.  Clearly label which bits of any notebooks would eventually be in a library, and which would be user-level code examples.  E.g. in current notebooks, all class definitions would go into cube-explorer, not user notebooks.

1. [x] **ACTION Continuum:** Create a document (at least some bullet points on the cube-explorer wiki?) discussing overlap between the various libraries involved -- should some of the available functionality of some libraries be deprecated, with those operations more naturally/efficiently/effectively performed elsewhere?  It would be good to suggest best practice for when to use features from Cartopy and from HoloViews.




# 2016-02-09

Met Office: Mark, Philip

Continuum: Jean-Luc, Philipp, Jim, Ryan

1. We need a solution for sharing notebooks across the consortium, and if at all possible, the notebooks need to be backed by a live server, because of their expected reliance on dynamically queried data held elsewhere.  External services to consider include:
    * MyBinder: The Met has used previously; free, but notebooks disappear after a time
    * Anaconda Cloud: Live-server support not scheduled to go online for several more months

    Options for running our own server, e.g. on continuously running Amazon Web Services cloud server:
    * Trial VM for Anaconda Enterprise Notebook server
    * Full Anaconda Enterprise Notebook server (expensive!)
    * JupyterHub

    We'll need to consider partner institutions, long-term support, and potential migration at end of project.
Mark emphasized that we need to be able to run locally with no network connection, and Continuum clarified that the notebook server was only for the purposes of sharing results, and the actual notebooks will not depend on the notebook sharing server.  The trial VM might work, but probably the quickest path forward would be to set up JupyterHub on a trial basis.

1. As for the actual cube-explorer software, Philipp proposed wrapping external cube-like data as a general n-D gridded structure, akin to how we currently wrap external columnar data (Pandas, etc.).  This will nicely round out HoloViews, bringing it back to the n-D gridded data where it started, but this time supporting general-purpose external containers as well.  We discussed various tradeoffs and alternatives, and one big takeaway is that users will normally have spent a good deal of time thinking about the dimensions that they include in their cubes, and they will probably want to use direct indexing rather than querying to access that data where possible.

## Actions:

1. [x] **ACTION Continuum:** Look into the feasibility of setting up JupyterHub on AWS.

1. [x] **ACTION Continuum:** Give feedback on the details of the initial user story, noting areas where more information is needed to help us get started, so they can write a template that will help structure future user stories.

1. [x] **ACTION Continuum:** make a concrete proposal for how to wrap n-D gridded data, illustrating tradeoffs and decisions we need to make so that we can get feedback from the Met on architecture choices.


# 2016-01-27

Attending: Mark Hedley, Philip Elson, Jean-Luc Stevens, Philipp Rudiger, James Bednar, Ryan Renfrow

1. Brainstorming around how to start:
   - Development will be based around user stories.
   - The Met will develop some user stories initially
   - The Met will use those to create a template for consortium members to write their own stories

1. The Met Office has set up a GitHub project <https://github.com/CubeBrowser/cube-explorer>
   - [x] **ACTION The Met:** Make github issues for some initial small set of user stories, labelling them appropriately
   - [ ] **ACTION The Met:** Use the repo's wiki to create a template for a user story
   - There will probably be one issue for the draft story (or maybe a wiki page?), plus a separate issue for brainstorming and general
   - discussion
   - Each user story should point to specific data, perhaps illustrated in specific notebooks, to be concrete
   - Other issues will be raised (and tagged with an appropriate github label) for more speculative ideas that may someday turn into user stories
   - During the project, code will be developed in this repo first and then moved into other repos as necessary (Iris, HoloViews, etc.)
   - Long term this repo may end up being no more than a set of examples, but may also end up hosting a permanent "glue" package installable separately from Iris and HoloViews (depending primarily on the amount of code involved)

1. Workflow
   - Initially plan for Met Office to be in charge of merging pull requests into the main repo
   - Make sure this doesn’t slow Continuum down, let them know if we need merge power
   - Continuum will develop on a fork of the repository (now set up as <http://github.com/ContinuumIO/cube-explorer>) and submit PRs to <https://github.com/CubeBrowser/cube-explorer>
   - [ ] **ACTION Continuum:** Set up Travis CI at both repositories to do continuous integration, including using flake8 to enforce PEP8 compliance for source-code formatting
   - [x] **ACTION Continuum:** See if Anaconda Cloud will fit our needs for notebook sharing, or whether some other service would be more suitable (e.g. binder?).  Quick static example with HoloViews using Anaconda cloud: https://anaconda.org/jlstevens/test/notebook
   - [x] **ACTION The Met:** resurrect the Met's example notebook environment from October, as a starting point, and pass on a pointer to it <https://github.com/pelson/iris-cube-nav>
   - For consortium members, will need an out-of-the-box installation solution for the software
      - `conda -c <channel> install <something>` , in general
      - We'll build conda packages on a regular but not continuous schedule, so that any release will be conda installable
      - For the first month we'll probably focus on directly using git, but once we have things worth spreading outside the immediate people involved, we'll focus more on distributing software via formal releases in conda
   - We'll use PRs for code review -- first Continuum will review internally, then Met Office will approve and apply the changes to the main repo.  PRs will usually include some sample notebooks allowing review.
   - To avoid having to pass around a lot of large data files, we'll use Iris's support for URI, local file, and OPeNDAP data sources, using publicly available data
   - We can also use two smaller data sources inside the SciTools <https://github.com/SciTools> repository
   - [x] **ACTION The Met:** Send pointers to them and examples of usage if possible
   - Continuum will discuss development on an open channel, keeping the Met in the loop rather than waiting until software is consider complete
   - [x] **ACTION Jean-Luc:** Send out instructions on setting up gitter for the git repo for use in such discussions

1. Possible large-scale architecture options, along with some of my own thoughts on suitability:
   1. Convert an Iris cube into a HoloViews object (no longer needing the original cube, at least not for plotting) -- easy to do and will provide full power of HoloViews for plotting, but unlikely to be feasible in general, since the Iris cube won't always have all the actual data within it, which could be quite large in any case
   2. Wrap a complete Iris cube inside a HoloViews Container -- could be difficult to exploit combinatorial expressiveness of HoloViews, unless we can closely mirror the internal structure of the cube within this container
   3. Support having HoloViews Elements store their actual data arrays (and some metadata) within a cube, and then build up a Container to collect such Elements in a way that matches a cube's structure -- requires changes to HoloViews that may seem very specific to one application, but perhaps we can express this support in a general way
   4. Some other approach, e.g. a hybrid between these.

1. We'll be guided by the initial user stories to make decisions about these options.