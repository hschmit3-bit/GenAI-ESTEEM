# BallHawk: Implementation and Ethics Write-Up

Harrison Schmitt · ESTEEM Gen AI Final Project · December 2026

## 1. Product judgment

I wanted to choose a project on a real problem I'd observed in my time as a football player. I often observed assistant coaches and graduate assistants breaking down hours of practice and game film so the coaches above them could take the data and use it to make gameplans for the offense and defense. For a college program, this process often took all weekend, from Saturday night to Monday afternoon, a very time consuming process. I wanted to design an AI to help speed this process along. I soon realized that BallHawk would not be able to carry the responsibility for tagging the plays by itself, and the camera quality is not always good enough to get above 95% confidence. Rather than build it for accuracy, I decided it would be best to build it for easy review by a coach, helping the coach move at their own pace but enabling them to get tedious work done in a much faster timeframe. Like we talked about in one of our final lectures, I want to avoid replacing Graduate Assistants with AI, because working as a GA is often how a young coach learns and develops into someone who can take over a job at another school. While their work is tedious, the experience is very rewarding to them and their career.

## 2. Building with AI

As a part of my philosophy around review, I added a yellow highlight around cells that the AI model would mark as a low-confidence assumption. Before exporting their CSV file to their spreadsheet of choice, Ballhawk would require the coach to confirm each highlighted value by clicking a checkmark. However, this felt like it could be made much more efficient. I decided to include an option at the top of the data field to "Confirm All". AI suggested I leave it alone, or allow coaches to proceed to CSV export without confirming, but I wanted a simple way for a coach to quickly identify the unconfirmed data and weigh whether or not it deserved further oversight. For example, a down and distance labeled at 2nd&7, where the reality is 2nd&8, is not that big of a deal. But misidentifying a defensive coverage could be disastrous if offensive coaches are trying to design plays to beat those assumed coverages.

Building with AI was an incredible experience, as I am already limited in my coding skills. I was impressed with the fidelity that Claude and Replit were able to create within an hour of working together. However, both AI models missed some very easy mistakes that were caught by peer review. The biggest mistake was a banner that was meant to count the amount of cells that needed review (ie 5 of 15 unconfirmed). Both Claude and Replit took that example text, and rather than coding it in as a "count" of the unconfirmed cells, simply printed "5 of 15 unconfirmed" as a string, regardless of the actual number of cells.

## 3. Risks and trade-offs

The two biggest risks are:

1. Coaches becoming over-reliant on the model to the point where they export unconfirmed AI guesses into their larger dataset, and compounding errors down the line when coaches and coordinators are making gameplans based on that data. Football is a game that looks like checkers but plays like a chess match between coaching staffs, and making mistakes in your preparation could lead to disastrous misplays and poor strategy. It reminds me of what Toby shared with our class about his understanding of reflective agency, and I tried to take his advice and design the correct level of instrumental agency while also maintaining the reflective agency of the coach/user.
2. Security and protecting team strategy: models need to have decent security measures to protect from other teams gaining access to their practice film, especially when the AI model could be the source of the breach.

## 4. Safeguards and limits

To safeguard against the most common issues, I built a check before the CSV can be exported to be sure that all cells that contain values have high-confidence and are confirmed by the coach. The Confirm All button does not fill in any values, and blank cells are highlighted in red for manual coach input. However, a coach can still proceed with blank cells, just not ones with information the AI wrote on a whim from a bad camera angle. The coach can also just ignore the yellow highlighted cells by clicking "Confirm All".

The main limitation of BallHawk is that the AI is still simulated. I couldn't find the right kind of film to start training an AI agent, and I have a feeling it would be much more difficult to train than other AI's that use video data. Football film is notorious for being blurry, having bad angles, and not doing well in poor weather conditions. Combined with my lack of computer science experience, these facts drove me to focus more on a simulated AI experience with scripted responses for each scenario.

## 5. Entrepreneurial learning

The main lesson was that I need to test my riskiest assumption as quickly and as cheaply as possible. While I could have built an AI model and started getting real numbers on the accuracy of the model, the simulated style was a better test for the workflow. The Wizard of Oz style proved that the experience works, leaving claims about accuracy aside before I start building a costly model. The cheapest way to test BallHawk was the peer review system, which caught some key errors in data types and confirmed/unconfirmed cells that neither Claude nor Replit caught. I think I'll be able to take that kind of lesson directly into my career in healthcare, and learn to build prototypes for new innovations quickly and cheaply, leave some more technical aspects assumed, and allow patients and other healthcare professionals to give honest input without worrying about how much time or effort I had spent on something they were about to criticize.
