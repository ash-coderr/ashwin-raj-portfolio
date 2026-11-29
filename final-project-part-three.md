| [Home Page](./) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Final Project, Part III: Call Home

## The final data story

**[Call Home](https://carnegiemellon.shorthandstories.com/call-home-ashwin/index.html)**, a Shorthand data story about how much in-person time international students have with their parents, and simple ways to stay close.

## Changes made since Part II

The biggest changes came from the user interviews. All three participants responded well to the topic and the animations, but every round of feedback pointed to the same problem: the charts needed to explain themselves faster, with less text around them.

The music-player seek bar, the hook of the story, was the chart people struggled with most. I redesigned it to work like a real music player: orange now fills the weeks my mom and I have already shared, gray shows the weeks still ahead, the player is shown in "playing" mode instead of paused, and the time counters read "966 weeks" and "−38 weeks" like a song in progress. I also added one line under the title explaining how to read it. While redesigning it, I corrected my own numbers: I lived at home full-time until 18, then was home about five weeks a year during undergrad and my first job, so the total is about 966 weeks rather than the 1,248 I first used.

I combined the visa wait times and the trips chart into a single image, so the "Why only one visit a year?" section fits in one frame instead of two. I removed the extra text beside the planes, and I brought Canada back as a comparison using car icons, as one participant suggested. Canadian H-1B workers don't need a visa stamp, so the cars make the contrast with India's planes and long appointment waits immediate.

On the time-together timeline, I labeled every part of the day (sleep, work, free and awake) so no area is blank, and added dotted orange lines connecting the shared hours to the "Our time together" row. [Add any other changes you made, for example the cooking card photo.]

## The audience

The story is for international students and early-career workers in the U.S. whose parents live abroad, especially students from India like me. India is the largest source of international students in the U.S., and most students who stay to work go through the H-1B process, which shapes how often they can travel home. A secondary audience is anyone who lives far from their parents.

The interviews confirmed this focus. My three participants were two international master's students in their 20s (one in Information Systems Management, one in Arts Management) and an undergraduate student. They said the topic was something they hadn't thought about before, and one said "The Space Between Us" conveyed the story accurately on an emotional level.

To make the story work for this audience, I made several adjustments. I kept the tone hopeful, after instructor feedback that some students might feel anxious: the story talks about time "to make count," avoids any language about parents dying, and turns upward in the second half. I wrote in first person, so the data feels like a real experience instead of a statistic. And I ended with practical actions the audience can take right away, starting with my own habit of calling my parents while I cook.

## Final design decisions

**One accent color.** Every chart uses orange for the one number that matters and gray for everything else, so readers' eyes go straight to the point.

**Takeaway titles.** Each chart's title states its message ("Why only one visit a year?", "4.5 hours a day that belong to both of us") instead of describing the data.

**Visual metaphors.** I replaced plain bar charts with familiar objects: a music player for time with my mom, calendar pages for visa waits, and planes and cars for trips. The interviews showed that metaphors only work if they are instantly readable, which is why the seek bar went through the most revisions.

**Honesty over drama.** Good Charts (Chapter 6) separates persuasion from deception, and I tried to stay on the right side of that line. I used remaining life expectancy at age 60, not life expectancy at birth, which would have understated a parent's remaining years. I printed every assumption under the chart it affects. For the trips chart, I considered rounding the icons to whole trips (one plane for India, two for China), but that would have made China look like it travels twice as much when the real numbers are 1.4 and 1.7. I kept partial icons so the picture matches the data.

**Choosing the data that fits the story.** I removed a Pew Research chart about parents wanting more contact, because it surveyed U.S. families and didn't represent parents in India. I kept India's official Sample Registration System life tables instead of switching to WHO data, because the story focuses on India. I also dropped a planned interactive calculator so the story stayed short and focused.

**Light, consistent layout.** The story uses a light theme with Poppins for headings and a clean sans-serif for body text, so charts and text read as one piece.

The thing that stands out most from this process is how much the user research changed the charts. Designs that made sense to me, like the seek bar, weren't obvious to someone seeing them for the first time.

## References

Full references are listed in the References section of the [Shorthand story](https://carnegiemellon.shorthandstories.com/call-home-ashwin/index.html). The main sources are:

**Data**

- Karun, S., McDougal, L., & Singh, A. (2025). [Sex disparities in health of older adults in India: Assessing the morbidity-mortality paradox through disability-free life expectancy](https://link.springer.com/article/10.1186/s41118-025-00247-2). *Genus, 81*, 11.
- Schachter, J., & Rukh-Kamaa, A. (2024). [*Nonimmigrant admissions and estimated nonimmigrant individuals: 2022*](https://ohss.dhs.gov/topics/immigration/nonimmigrant/nonimmigrant-fact-sheet). U.S. Department of Homeland Security, Office of Homeland Security Statistics.
- U.S. Department of State. (2026, October 21). [*Global visa wait times*](https://travel.state.gov/content/travel/en/us-visas/visa-information-resources/global-visa-wait-times.html).
- Berinato, S. (2023). *Good charts: The HBR guide to making smarter, more persuasive data visualizations* (updated and expanded ed.). Harvard Business Review Press.

**Images**

- Cover photo (airplane window at sunset): Photo on Pexels. 
- "Playing on Fast Forward" background: Photo on Unsplash
- "Call while you cook": Photo by Anna Shvets on Pexels.
- "Schedule a call": Photo by RDNE Stock project on [Pexels](https://www.pexels.com/photo/person-writing-on-a-calendar-7581018/). [Pexels License](https://www.pexels.com/photo-license/).
- "Bring them here": Photo by Yasemin Gunes on [Pexels](https://www.pexels.com/photo/flight-dawn-landscape-nature-14600241/). [Pexels License](https://www.pexels.com/photo-license/).
- Charts: created by the author with Claude (Anthropic), using the data sources above.

**My calculations**

- **Weeks with my mom:** home full-time until 18 (18 × 52 = 936 weeks), plus about 5 weeks a year from 18 to 24 (6 × 5 = 30 weeks), for about 966 weeks. Weeks ahead: about 19 years of life expectancy at 60, with one two-week visit a year, for about 38 weeks.
- **Time together:** assumes everyone sleeps 11 p.m. to 7 a.m. local time, I work 9 a.m. to 5 p.m. on weekdays, and my parents are at home during the day; India is 10.5 hours ahead of U.S. Eastern Time in November.
- **Appointment months on the calendar chart:** the Oct. 21, 2026 snapshot date plus each predicted wait.

The data files I compiled are in this repository and documented on the [Part I page](final-project-part-one.md#4-the-data). Images were chosen following the [CMU Libraries guide to using images](https://guides.library.cmu.edu/usingimages).

## AI acknowledgements

I used Claude (Anthropic) in this project for:
- **Data:** finding public data sources, checking them against the original publications, and compiling the numbers into the CSV files in this repository.
- **Charts:** creating the chart images in Python from my data, and revising them based on my interview feedback.


I also used Shorthand's AI companion to help with some of the transitions in the story.

I chose the topic and made the final decisions on the story, design and data. I wrote my personal story, built the story in Shorthand, conducted the interviews, and decided which feedback to act on.

## Final thoughts

When I started this project, I wasn't confident I could pull it off. No single dataset had everything I needed, so I had to gather data from several sources and combine it myself: life expectancy from India's official life tables, travel data from the Department of Homeland Security, and visa wait times from the U.S. State Department. Professor Goranson's reassurance that this approach was valid gave me the confidence to go ahead with the idea.

In the end, this became a personal story. I think it will resonate most with Indian students who came to the U.S. to study and stayed to work, because that's my own path. I had hoped to make it relevant to all international students, and to include more data on China in particular, but I ran out of time. That's the first thing I would add with more time.

What I hope readers take away is simple: the time we have with our parents is shorter than it feels, and small habits can make a real difference. If even a few readers call home a little more often after reading it, the story has done its job.


