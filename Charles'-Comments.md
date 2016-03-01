*Comments for Coursera peer review*

## [Project link][proj]

* Markdown supports [numbered lists][mdnum]
* I found `PROPDMGEXP` and `CROPDMGEXP` odd and irritating, but did
  you find a formal specification for them somewhere (that indicates
  that only K/M/B are valid entries)?
* You write "465934 entries have no unit at all". It would be better
  to replace "465934" with the in-line R expression that returns that
  value. That way if your data changes (for example, you decide later
  to subset it), the report will automatically adjust to update the
  value.
  * I see you're doing that at the end of the report for the CA flood value
    * BTW the $116B California flood is an error in the data. From the
      description (`$REMARKS`) it's really a $70M flood, and there's
      no record of such a massive event in the news from that time.
* You're using `subset()` rather than `[]`; I'm curious what the
  group's / Scott's feeling on that is.
* I like your by-state bar graph, the `geom_text()` event labels are nice.
  * Ah! Use newlines! ggplot in particular will happily allow a newline
    after a `+`. It makes the code a LOT more legible.

[mdnum]: http://rmarkdown.rstudio.com/authoring_basics.html
[proj]: https://github.com/squirrelandr/NOAA-data-analysis-RMD