# 2016-02-23

Neil joined call, Mark brought him up to speed

Jim went over action items and status updates:

* Jean-Luc finished JupyterHub setup and has whitelist approach, just need access
    * Jean-Luc suggests using JupyterHub to show via screen share for weekly meetings, so that people can then easily try out *whatever has been demoed
    * Anaconda cloud at some point in next few months is expected to have live notebook support, so the JupyterHub solution may be temporary
    * Mark excited to get things “spread out” and get a lot of collaborators involved
    * There is a short README in share/ on JupyterHub server explaining how to share notebooks
* Philipp submitted PR for proposal on how to structure things in general, how to wrap Iris cubes, and demonstrated this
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

* Mark: keep API interface as simple as possible (knock out some small things we know we want now, but don’t add a bunch to HoloViews interface)
    * Slicing, selection, aggregation
    * Use Wiki to show relations between Iris and HoloViews and recommendations for what to use
* Put action items and notes in shareable place for all to see
* Philipp to continue documenting code and notebook
* Jean-Luc brought up there is no documentation yet about how to add a new HoloViews element
    * Create documentation on HoloViews website around general element
    * Create documentation on Cube Explorer  for geo-specific element example that points to HoloViews documentation
* Jim Action: Check with Met Office about posting meeting minutes to repository Wiki