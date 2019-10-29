# Alexa Adelphi Academic Calander Interface (AAACI)
<p align="center">
	<img src="https://cdn.discordapp.com/attachments/620384332049022993/638224320707035137/OwoAcci_PNG.png">
</p>

The following is the documentation for the Alexa Adelphi Academic Calendar Interface (AAACI). This document will explain any details that a user may need to use the AAACI Alexa skill. This Alexa skill will allow a user to query the Adelphi academic calendar for certain information.


## Prerequisites
- You must be connected to the internet.
- Adelphi’s academic calendar web page must be reachable from the internet and be functional.
- Adelphi’s academic calendar web page must be of the relatively same format as it was upon creation of this skill (2019).
- You must adhere to any other normal Amazon Alexa skill requirements such as, but not limited to, being understood by Alexa, Alexa being powered, and possibly other requirements.
- You must have an AWS developer account.


## Opening the application
Assuming you have set up everything correctly in your developer console (see [README](https://github.com/brianseidl/aaaci#aaaci)), you must begin with key phrase "Adelphi Academic Calendar."  Alexa will then respond with, "Welcome to Adelphi Academic Calendar."  You will now be able to interact with our Alexa interface.

# Commands
There are several types of processes that you can have Alexa perform.

## Check Day
These will all tell you what event(s) are taking place and if it on a range of time it will tell you the specific dates that it is on. The range can either be a relative term, like “This Month” or “Next Week”. If two dates are specified, they must be specified for the day. If you only specify a year, the query will be rejected, and you will have to ask again. If a relative term is specified it will override the end day provided.

You can ask about what is happening on:
- a specific date
- a range of dates
- next week
- this week
- next month
- by specifying a month

### Requirement
You must provide a valid day, any data missing from your statement will be assumed by Alexa. You can optionally provide a second day, that serves as the end point of your query.

### Phrases
- what's happening {day}
- what is happening {day}
- check {day}
- Is there anything between {day} and {endDay}
- Is there anything on {day}
- What is going on on {day}
- What is going on {day}
- What is between {day} and {endDay}
- What is during {day}
- Check Day {day}
- Check Date {day}
- What is on {day}


## Check Event
You can ask Alexa when a certain event is. Please note that this skill is approximate as we want to maximize the likelihood that you find the result you are looking for we make sure that at least half of the event description you are looking for shows up. For example, you can just ask for “thanksgiving” and it will tell you when thanksgiving break is (assuming thanksgiving is in that term). If you ask for “finals” you will get when “Finals End” and “Finals Begin” (assuming those are events in that term). However, that means if you are very non-specific and just ask for say, “day” you may get more results than you wanted.

### Requirement
You must specify what term (Season and Year) to check. You cannot provide the term in the initial invocation due to Alexa limitations, and will be re-prompted after your initial invocation.

### Phrases
- When do {event}
- When are {event}
- When does {event}
- when do {event} begin
- When does {event} begin
- When do {event} start
- When does {event} start
- What day is {event}
- When is {event}


## Check Duration
You can ask for how many days until a certain event takes place If it is an event that spans multiple days, it will tell you on which days the event takes place, and how long until the event starts. If the event is on a single day, it will tell you that day, and how long until it takes place. Similar to “Check Event” Alexa will return all of the events that are similar to what you asked for.

### Requirement
You must specify what term (Season and Year) to check for. You cannot provide the term in the initial invocation due to Alexa’s limitations, and will be re-prompted after your initial invocation.

### Phrases
- How many days until {event}
- How much longer until {event}
- How long until {event}
