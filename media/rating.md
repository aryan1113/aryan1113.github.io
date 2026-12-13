---
last_modified: 2026-05-03T20:22:22+05:30
layout: default
published : true
title: ratings for everything I've seen
permalink: /media/rating/  
hidden : true
description: All movies I've watched from 2021-present
--- 

<br>

### A simple heatmap showing how many movies I saw 

![heatmap displaying movie counts by month](../assets/movieCountbyMonth.png)

Please please please don't wham me if you think ratings (in stars) do not match with your perception, <br> 
All of these were recorded right after I saw the film, with older ones being assigned a score of 0, back when I did not rate movies I saw.

<div style="margin-bottom: 30px;">
  <input type="text" id="movieSearch" class="movie-search-input" style="margin-bottom: 8px;" placeholder="Search for a movie">
  <div style="color: #777; font-size: 0.90rem; line-height: 1.4; padding: 0 5px;">
    <em><strong>Filter by genre:</strong></em> Action, Comedy, nonsensical, Sci-Fi, Horror, Drama, Romance, Documentary, Anime, War, Coming of Age, Thriller<br>
    <em><strong>Note:</strong></em> pls limit to single word queries, this is a naive search, search for one attribute at once
  </div>
</div>

<h3> Head over to </h3>

<script>
document.addEventListener("DOMContentLoaded", function() {
    const searchInput = document.getElementById('movieSearch');
    
    // Group movies into visually appealing cards dynamically
    let h3s = Array.from(document.querySelectorAll('h3'));
    const allMovieNodes = [];
    
    h3s.forEach(h3 => {
      // Exclude navigation / heatmap h3s by checking if next sib is a UL
      if (h3.nextElementSibling && h3.nextElementSibling.tagName === 'UL') {
        const wrapper = document.createElement('div');
        wrapper.className = 'movie-card';
        h3.parentNode.insertBefore(wrapper, h3);
        
        let ul = h3.nextElementSibling;
        wrapper.appendChild(h3);
        wrapper.appendChild(ul);
        allMovieNodes.push(wrapper);
      }
    });

    // Real-time Search
    searchInput.addEventListener('input', function(e) {
        const query = e.target.value.toLowerCase();
        allMovieNodes.forEach(card => {
            const textContent = card.innerText.toLowerCase();
            if(textContent.includes(query)) {
                card.style.display = 'block';
            } else {
                card.style.display = 'none';
            }
        });
    });
});
</script>

- [Watch List for 2026](#WatchList2026)
- [Series from 2026](#Series2026)
- [Watch List for 2025](#WatchList2025)
- [Watch List for 2024](#WatchList2024)
- [Series from 2024](#Series2024)
- [Watch List for 2023](#WatchList2023)
- [Series from 2023](#Series2023)
- [Series from long ago](#OlderSeries)
- [Watch List for 2022 and 2021, all mixed up](#WatchListOldBollywood)
- [Watch List for older Hollywood movies](#WatchListOldHollywood)

<hr style="border:2px solid gray">

<div id="WatchList2026"></div>

## Watch List 2026

### The Odyssey
- **Rating**: ★★★★☆ 9
- **Genre**: Action
- **Date** : 26 July 2026
- **Brief Review**: 
The visuals were amazing, great storytelling paired with a strong immersive audio set.
Probably one of the best movies I've seen in a theatre, great pacing.

### Voicenotes for Isabelle
- **Rating**: ★★★☆☆ 6
- **Genre**: Romance
- **Date** : 25 July 2026
- **Brief Review**: 
interesting story to begin with, but would need to see the film through to fully unfurl the story, looks promising and a bit rocky on the emotional front, curiosity drives me.
Update, did finish this through, feel-good movie, thoda cringe and stereotypical in the end, where they setup a cart near a concert for hippies.
I'm happy they didn't force a connection between the two lead roles tho.

### Angry Birds 2016
- **Rating**: ★★★★☆ 9
- **Genre**: Comedy
- **Date** : 22 June 2026
- **Brief Review**: 
Loved the storytelling, especially the weird battle cries, great rewatchability. Love how Red and Mighty Eagle both have an arc.

### In the Name of the Father 1993
- **Rating**: ★★★★☆ 8
- **Genre**: Drama
- **Date** : 21 June 2026
- **Brief Review**: 
Saw this with no context in what this was going to be.
Very strong storytelling and pacing, love how scenes connect and the story unfurls, you cannot wrap your head around for quite some time.
Love the scene where as a sign of respect they have a burning paper shower. Goes a long way to show how one mistake could turn your life around (reference to the end of the movie haha).
But yes, definitely not the kind I would watch online, would need to have company to see this.

### The Devil Wears Prada 2
- **Rating**: ★★★☆☆ 6
- **Genre**: Drama
- **Date** : 24 May 2026
- **Brief Review**: 
Well definitely not my forte, missed a lot of technicalities, but wrong on my part to expect a drama to have this.


### Lets Be Cops 2014
- **Rating**: ★★★★☆ 9
- **Genre**: Comedy
- **Date** : 6 April 2026
- **Brief Review**: 
Goated, has everything you would expect of a comedy movie. Has the token courageous cop, the corrupt cop, the love interest, the weird protagonist.
Plus, one of the protagonists is from 'White chicks', very predictable arc of two best friends having a fight and then bond over the troubling times.
Bit cliche, but sure can ignore those. Great ending, has a lot of callbacks

### Arrival 2016
- **Rating**: ★★★☆☆ 7
- **Genre**: Sci-Fi
- **Date** : 5 April 2026
- **Brief Review**: 
Loved the storytelling throughout, amazing way to piece up the story through what seemed like flashbacks.
Towards the end it's beautiful to see the story piece itself together. Bit of a paradox, but still interesting.
Had a couple of token characters which lacked depth, but well I wasn't expecting much from this either.

### Project Hail Mary
- **Rating**: ★★★★☆ 9
- **Genre**: Sci-Fi
- **Date** : 3 April 2026
- **Brief Review**: 
Great storytelling, loved how they potrayed rocky. Amped up my understanding of why humans seek companionship.
Visuals were quite appealing, although I feel I might have lost all appreciation for art. 
Few loopholes, but definately can let go of it, the story is quite captivating. Even with very limited words and expressions, rocky does a beautiful job.

<hr style="border:2px solid gray">

<div id="Series2026"></div>

## Series from 2026

### Loki S1-S2
- **Rating**: ★★★★☆ 9
- **Genre**: Sci-Fi
- **Date** : 6-13 December 2026
- **Brief Review**: 
Well Shrivastava casually mentioned that we should watch this, Divyansh hadn't seen this either, and I only rememebered seeing the first few episodes post which I gave up because I couldn't wait for a week for the story to continue.
Pretty strong story, with a bit over the top (or well Divyansh did argue against calling this overacting, as they just did what they were paid for haaha).
S2 was a bit paced, felt they could break it down into another season, and they were rushing at the end to just get done with the script, compared to S1 where the plot moves slowly.

### The Boys S1-4
- **Rating**: ★★★★☆ 8
- **Genre**: Sci-Fi
- **Date** : March 2026
- **Brief Review**: 
Did cover most of these with Divyansh and Shrivastava, I did not pay close attention tho, as I would jump into the kitchen to get a tadka done, or hop for a quick call. Lovely storytelling, quite captivating.
I did manage to skip a few episodes as I went to Mahajan's, but got a quick revision in like 10mins lmao.
Decent watch, I'm still uncertain on how I could watch a web-series on my own.

<hr style="border:2px solid gray">

<div id="WatchList2025"></div>

## Watch List 2025

### Dhurandhar 2025
- **Rating**: ★★★★☆ 9
- **Genre**: Action
- **Date** : 25 December 2025
- **Brief Review**: 
Happy Christmas folks, saw this in the theaters as well, pretty daunting task. Loved the attention to detail, the sounds were crisp and immersive, from the water gushing through the dam + autos blaring in the bazaar, even the calmer moments in the film felt perfect. Ignoring the political aspect of this film seems impossible throughout. Some songs do seem excessive, but overall great soundtrack, did sound a lot like Hanumankind and Doja Cat. Few plot holes, where everyone forgets how injured the characters are in a fight, but pretty easy to look over. Overall fascinating movie, might as well watch the second half in March next year, just for the sake of it.

### Demon Slayer 2025
- **Rating**: ★★★★☆ 9
- **Genre**: Anime
- **Date** : 21 September 2025
- **Brief Review**: 
Saw this in the theatres with friends that were super into anime, to be honest I get the craze. The crowd was excellent to be around, did hype up every possible entrance no matter how small the story seemed to be. Amazing visualizations, although I kinda missed out on the story a bit, as it felt like too many story lines all happening at once, similar to Witcher. Turns out it encapsulates event of a single night, and this will be potrayed in a series of 3 movies. Pretty interesting concept, would recommend as a gateway drug.

### Karthik Calling Karthik 2010
- **Rating**: ★★★★☆ 8
- **Genre**: Thriller
- **Date** : 26 July 2025
- **Brief Review**: 
A strong 8, especially for the crowd I got to see this with. Had seen this in pieces and bits long ago, but could not build a coherent story. 
Seeing this from Mahajan's theatre was something of it's own, I'll highly recommend doing this if you're in / around BLR atleast once. 
Coming to the plot, pretty early on it gets a bit predictable but still keeps you hooked, also you get amazing dance breaks : )

### Se7en 1995
- **Rating**: ★★★★☆ 8
- **Genre**: Thriller
- **Date** : 12 June 2025
- **Brief Review**: 
Thriller, very captivating. Saw this with Divyansh, pretty shitty ending but yes none of us were expecting a good enough ending. 
Could predict some of it, but the way it unfolds is bizzare and disturbing. 
Good movie, but neither would watch this again nor recommend this to anyone.

### Magic Mike
- **Rating**: ★☆☆☆☆ 2
- **Genre**: nonsensical
- **Date** : 17 April 2025
- **Brief Review**: 
Has no plot except for Channing Tatum dancing
        
### The Lego Batman
- **Rating**: ★★★★☆ 9
- **Genre**: Action
- **Date** : 8 April 2025
- **Brief Review**: 
Great fun movie for kids, lots of teeny tiny jokes. Stupidly funny, loved it

### Palm Springs 2020
- **Rating**: ★★★★☆ 9
- **Genre**: Drama
- **Date** : 1 March 2025
- **Brief Review**: 
Love the teeny tiny details like Sarah stealing the wedding cake with the miniature toy on it
The know you past conversation strikes a train of thought
Not them seeing dinosaurs haahah, but the movie follows a template of having a weird middle part where the protagnists argue 
They have a shamless edx promotion too, but they do hide the apple logo 
Sounds like bullshit, did Sarah go through an equivalent of a physics undergrad 
Adam Sandler made a sci-fi movie, low how predictable and childish the movie is.
You get one sentence, Adam using all connectors known. Great that they also informed the 'hunter' guy.
I feel a strong majority of my discomfort arises from this notion of my to not be sad, an image that is hard to maintain. It's not that the image is not shattered, it has happened quite a few times. It should not feel liberating to break the image, not having the image is a stronger liberation.

### Demolition 2015
- **Rating**: ★★★★☆ 8
- **Genre**: Drama
- **Date** : 11 February 2025
- **Brief Review**: 
fun, captivating totally nonsensical but in a fun way
Weird movie to watch into 1month of meeting someone
Well we had an weird conversation a day before, for me not being sensitive enough and not being responsive. Felt Jake Gyllenhaal was that person for the first 40ish minutues, felt very weird and wrong to relate with the character for so long, for ignoring the little things that have been happening around. Maybe being nonchalant is a really bad adjective to be labelled, something which I got back in 2018. 
I should pay a bit more attention, lend more of an ear than a brain. 
Well I took a small break in between, talked to Shrivastava to ease myself, made Tea as it was a Tuesday. Heck yeah, even Mojo got his offer letter around 6PM. The second half made me realize that maybe I'm not that flawed of a person, the story wasn't that relatable.

### Dance Flick 2009
- **Rating**: ★★★☆☆ 7
- **Genre**: nonsensical
- **Date** : 17 January 2025
- **Brief Review**: 
fun, captivating totally nonsensical but in a fun way
Has references to Superbad, Twilight (insane i know) and the oh shit its white guys amazing callback
<hr style="border:2px solid gray">

<div id="WatchList2024"></div>

## Watch List 2024

### Easy A 2010
- **Rating**: ★☆☆☆☆ 2
- **Genre**: Coming of Age
- **Date** : 30 December 2024
- **Brief Review**: 
Starting feels dull, plot lacks any character, felt like a waste of time, had a stereotypical Indian character which I find very off-putting

### John Tucker Must Die 2006
- **Rating**: ★★★☆☆ 7
- **Genre**: Coming of Age
- **Date** : 29 December 2024
- **Brief Review**: 
Funny coming of the age movie, but tries to combine a lesson with the fun which ruins it all.
Kate kinda had tooo good of an ending to be true, but we all wished for it right

### Superhero Movie 2008
- **Rating**: ★★★★☆ 9
- **Genre**: nonsensical
- **Date** : 28 December 2024
- **Brief Review**: 
Kevin Hart being the token black guy, epic parody  film, has that one guy from the Airplane (1980) movie as well.
Combines the Xmen in a much smoother fashion
Titanium blades, they cut through diamonds; I'm not wearing any diamonds
Amazing Bonus credit / deleted scenes

### Swades
- **Rating**: ★★★★☆ 9
- **Genre**: Drama
- **Date** : 27 December 2024
- **Brief Review**: 
Great cinematic shots in the end, 
almost felt like an NRI who just had to return to his homeland to sort stuff out. Amazing watch

### Pineapple Express 2007
- **Rating**: ★★★★☆ 9
- **Genre**: nonsensical
- **Date** : 4 November 2024
- **Brief Review**: 
Plot holes, but okay fun to watch
Typical Seth Rogen, on similar topics, still fun

### Get Hard 2015
- **Rating**: ★★★☆☆ 7
- **Genre**: nonsensical
- **Date** : 4 November 2024
- **Brief Review**: Stereotypical, fun, story is not that captivating. Kevin Hart being a token black guy

### White Chicks 2004
- **Rating**: ★★★★☆ 8
- **Genre**: Comedy
- **Date** : 22 October 2024
- **Brief Review**: Amazing, funny, stereotypical

### Khosla ka Ghosla 2006
- **Rating**: ★★★★☆ 9
- **Genre**: Coming of Age
- **Date** : 1 August 2024
- **Brief Review**: 
Amazing, feel good melodrama, coming of age movie
Must watch with family, loved the cinematic shot at 2:01:41

### Hum Tum 2004
- **Rating**: ★★☆☆☆ 4
- **Genre**: Drama
- **Date** : 1 August 2024
- **Brief Review**: 
Meh, one should move on pretty early on
Predictable end, songs make the story seem rushed, else good/bearable

### Delhi Belly 2011
- **Rating**: ★★★☆☆ 7
- **Genre**: nonsensical
- **Date** : 5 May 2024
- **Brief Review**: Movie does not make sense, but is fun

### Bend It Like Beckham 2002 
- **Rating**: ★★★★☆ 9
- **Genre**: Coming of Age
- **Date** : 18 April 2024
- **Brief Review**: 
Amazing, fun, feels very indian and open at the same time, has a bit of cliche moments, 
but these are turned happening and exciting. Great watch.

### All Quiet on the Western Front 
- **Rating**: ★★★★☆ 8
- **Genre**: War
- **Date** : 17 April 2024
- **Brief Review**: Visually strong, how easily can lives be lost

<hr style="border:2px solid gray">

<div id="Series2024"></div>

## Series from 2024

### How I Met Your Mother S1
- **Rating**: ★★★★☆ 8
- **Genre**: Romance
- **Date** : 10 July 2024
- **Brief Review**: Fun to watch over dinner, but turns out 2din mein dekh lia

<hr style="border:2px solid gray">

<div id="WatchList2023"></div>

## Movies from 2023

### Fatherhood Kevin Hart
- **Rating**: ★★★☆☆ 7
- **Genre**: Documentary
- **Date** : 31 October 2023
- **Brief Review**: Cliche, theek hai tho. Powerful story 

### Uncharted 2022
- **Rating**: ★★☆☆☆ 4
- **Genre**: Action
- **Date** : 30 October 2023
- **Brief Review**: Nothing new, very cliche; waste of time

### A Brilliant Young Mind
- **Rating**: ★★★★☆ 8
- **Genre**: Documentary
- **Date** : 17 July 2023
- **Brief Review**: Idk mixed not boring tho, lacks conclusion

### The Boy Who Harnessed The Wind
- **Rating**: ★★★☆☆ 7
- **Genre**: Drama
- **Date** : 5 May 2023
- **Brief Review**: Great movie, talks about parenting  

### The Great Hack 2019
- **Rating**: ★☆☆☆☆ 3
- **Genre**: Drama
- **Date** : 23 March 2023
- **Brief Review**: seems like a movie for paraniods, more like a campaign on its own

### Wakanda 2022
- **Rating**: ★☆☆☆☆ 2
- **Genre**: Documentary
- **Date** : 11 March 2023
- **Brief Review**: 
Have I lost all appreciation of art
No fight sequence alongside very poor transitions, Not enough lighting at times
The art style feels a bit off, especially the goggles
2065 byte encryption bro wtf, Alse there is no such thing as euler angles
The Talokan chant sucks, sounds like Taloker bakery
Tf, ri/rio mentions she built her first machine when she was 3
Wakanda me IIT nai hai kya 💀
 
### The Theory of Everything
- **Rating**: ★★★★☆ 8
- **Genre**: Documentary
- **Date** : 29 January 2023
- **Brief Review**: Beautiful, wish Jane had more appreciation

### First Man 2018
- **Rating**: ★★★☆☆ 7
- **Genre**: Sci-Fi
- **Date** : 27 January 2023
- **Brief Review**: Great watch, has Ryan Gosling as well

<hr style="border:2px solid gray">

<div id="Series2023"></div>

## Series from 2023

### Jack Ryan S3
- **Rating**: ★★★☆☆ 7
- **Genre**: War
- **Date** : 24 November 2023
- **Brief Review**: Overpowered main character, but still a good watch

### Never Have I Ever S3
- **Rating**: ★★★☆☆ 6
- **Genre**: Coming of Age
- **Date** : 10 May 2023
- **Brief Review**: unneccesary ending, otherwise good

<hr style="border:2px solid gray">

<div id="OlderSeries"></div>
## Series before 2023

### Scam 1992
- **Rating**: ★★★☆☆ 7
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: One time watch, nice

### Special Ops
- **Rating**: ★★★★☆ 8
- **Genre**: Action
- **Date** : 
- **Brief Review**: ending bekar, but otherwise great show

### Rocket Boys 
- **Rating**: ★★★★☆ 9
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: kaafi great, makes you think about where we've reached  

<hr style="border:2px solid gray">

<div id="WatchListOldBollywood"></div>

## Bollywood Section

### Newton
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: ok-ok

### Dream Girl
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: timepass comedy

### Super 30
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: feel good jee era movie

### Midnight Runners
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: 
definitely not comedy, more like social issues pe movie. 
Wasn't expecting it to potray things in a thoda sa stereotypical way

### Shershaah
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: meh, felt a bit too off

### Udaan 2010
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: bhai kya tha ye, kyu dekha

### Masaan 2015
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: saddening to watch

### Tanshekt Films
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: 
kya conclusion tha iska, very confusing; felt more a propoganda film

### I'm not done yet Kapil Sharma
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: ye mai kyu dekha? Felt like a waste of time

### Udham Singh
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: kaafi touching movie, affected the way i think about revolution and stuff like that

### Why Cheat India
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: sirf starting ka 10-15mins good, baaki bekar, nice ending tho

### The Big Bull Abhishek Bachan
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: Alag perspective from the series, good for talkshow kinda ppl

### Om Shanti Om
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: 
might be a timeless classic, strong plot and can watch with any crowd
loved the songs, and how perfectly they felt with the plot

<hr style="border:2px solid gray">

<div id="WatchListOldHollywood"></div>

## Hollywood Section

### Good Will Hunting
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: ok-ok

### The 40-Year-Old Virgin
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Comedy
- **Date** : 
- **Brief Review**: funny timepass, nothing more. Plot isn't that strong maybe just fit enough for a watch with roomates

### The man who knew infinty
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: Great storytelling, got me hooked. Amazing casting

### Love Hard
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: idk what to say, predictable. Saw it just for Darren Barnet

### Free Guy
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: ok-ok, not much of a plot

### Inglourious Basterds
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: 
ajeeb uniquely weird, quite special for me as I watched this along with a bunch of strangers on the discord server of r/IndiaSocial, which seemed a pretty chill place

### Shang Chi
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: Great soundtrack, cannot say the same for the plot

### Venom 2
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: Noice, just like the previous iteration this one is better enjoyed with the Hindi soundtrack

### French Dispatch
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: art movie sorta, didn't like it tbh. Probably the only Timothee Chalamet I'll ever see

### Hacksaw Ridge
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: War
- **Date** : 
- **Brief Review**: confused about it, but it seems I really like war themed movies

### The Dictator
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Comedy
- **Date** : 
- **Brief Review**: funny but weird, would only recommed to watch once with friends, the jokes get repetitive soon

### King Richard - Will Smith
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: nice, feel good. Feels like Dangal but for Hollywood

### Ford vs Ferrari
- **Rating**: ★★★★☆ 8
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: racing hai, will be enjoyed by all; lovely storytelling

### Dont look up
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: mujhe pasand nai aayi, idk why. The cast was too underwhelming

### Driving Miss Daisy1989
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: kaafi sad, bahut emotional. That one person from VIT recommended this

### Colonia 2015
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: kaafi nice ending, gives hope

### American Hustle 2013
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: toxic,wild-great

### Cast Away 2000
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: starting ka 20min dekha, 720p me bekar dikhta hai, also meh plot

### Knocked Up 2007
- **Rating**: ★★★★☆ 8
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: weird-funny, beautiful ending

### War dogs 2016
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: nice story, somewhat mediorce ending

### Liar Liar 1997
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Drama
- **Date** : 
- **Brief Review**: umm funny but ending bekar

### Batman 2022 
- **Rating**: ★★★★☆ 9
- **Genre**: Action
- **Date** : 
- **Brief Review**: 
epic car chase, loved the entirety of the movie
great lighting paired with a super focused plot

### The Hangover 2009
- **Rating**: ★★★★☆ 8
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: montage at the end makes the movie complete bwahah

### The Hangover II
- **Rating**: ★★★★☆ 8
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: as epic as the 1st one

### The Hangover III
- **Rating**: ★★★☆☆ 7
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: smooth ending to the three part series

### Spies in Disguise 2019
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Anime
- **Date** : 
- **Brief Review**: childish movie, kaafi nice

### The Imitation Game
- **Rating**: ★★★★☆ 9
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: Amazing movie, great storytelling

### Call me by your name
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Romance
- **Date** : 
- **Brief Review**: wtf was this, weird

### Bumblebee 2018
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: cringe but good

### Lucy 2014
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: ye kya kyu banayi movie, science science over-acting

### Crazy Stupid Love
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Comedy
- **Date** : 
- **Brief Review**: amazing storytelling, ending kyu thi itni bekar, like the fight scene was the peak,that's all

### The Gray Man 2022
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Action
- **Date** : 
- **Brief Review**: good camera shots, kaafi zyada action

### Fallen Angels 1995
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Anime
- **Date** : 
- **Brief Review**: 
Great movie, unique camera angle, amazing soundtrack, 
emotional part bhi hai,reminds me of home, smooth ending tho

### 500 Days of Summer
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Romance
- **Date** : 
- **Brief Review**: Great songs, probably talks about the circle of life

### Scott Pilgrim VS the World
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Anime
- **Date** : 
- **Brief Review**: Great soundtracks, weirdly-cartoonish funny

### Wolf of Wall Street
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: kaafi bekar movie

### Fast and Furious Hobbs and Shaw
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Action
- **Date** : 
- **Brief Review**: unbearable cringe

### Date Night
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Comedy
- **Date** : 
- **Brief Review**: funny plot kya tha lol

### Thor 2022
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Action
- **Date** : 
- **Brief Review**: 
meh, too childish for me, skipped a lot
very poor storywriting

### Eternal Sunshine of the Spotless Mind
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Romance
- **Date** : 
- **Brief Review**: great movie, talks about why we should cherish our good times

### Dunkirk
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: War
- **Date** : 13 December 2022
- **Brief Review**: not a movie to watch at 4 AM in the night, great visuals

### Project Almanac
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Sci-Fi
- **Date** : 
- **Brief Review**: cool sci-fi, had the michael bay explosiveness

### Forest Gump
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: 
great movie overall, had a lot of I know this reference moments, 
typical 90's accent, amazing storytelling

### A Beautiful Mind 2001
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: 
Quite a lot of stuff to deal with, 
heavy informative story, appreciate the work Alicia put in

### Movie 43
- **Rating**: ★★★★☆ 9
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: 
Bad ending, otherwise fun and iconic
Has Hugh Jackman, Emma Stone and Chris Pratt along with a bunch of very iconic

### Snowden
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Documentary
- **Date** : 
- **Brief Review**: never saw it, incase they have a json of me too lol

### Project X
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: nonsensical
- **Date** : 
- **Brief Review**: another high school party

### Why Him 2016
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Romance
- **Date** : 
- **Brief Review**: no plot whatsoever, James Franco kinda goes downhill from this

### The Social Network
- **Rating**: ☆☆☆☆☆ 0
- **Genre**: Romance
- **Date** : 24 December 2022
- **Brief Review**: watched it till 5in the morning, great movie abt 2friends
