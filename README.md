# I Built an AI Video Editor that can edit Long-Form YouTube Videos. Here's How I Did It.

*How I used Claude, AI editing skills, reference videos, and a little human intervention to build my own personalised AI video editor.*

I'll be honest: video editors might not be particularly happy with me after this blog.

But before you judge, hear me out until the end. You might even end up appreciating what I've built.

<img width="2560" height="1440" alt="I Built an AI Video Editor that can edit Long-Form YouTube Videos" src="https://github.com/user-attachments/assets/44b3b8ca-6ce2-4a11-9b0f-7cd196b91093" />

Over the last few videos published on my two channels, both crossed 100,000 views. And here's the interesting part: both videos were edited with AI.

Until recently, most of what we saw AI doing was editing Instagram Reels and short-form videos. We also experimented with an AI-powered GTA 6 clipper that could automatically identify and cut clips.

But this time, I wanted to take things a step further.

I wanted to see if AI could handle long-form video editing.

And not just basic editing. I'm talking about cuts, B-rolls, motion graphics, sound effects, music, text animations, and everything else that goes into making an engaging YouTube video.

<img width="2560" height="1440" alt="Your own AI video editor" src="https://github.com/user-attachments/assets/a06db9b2-1940-41a0-b013-99b7fed5e06e" />

What I want to share here isn't just a prompt that you can copy and paste. I want to walk you through the entire process of building an AI editor that understands your editing preferences, learns from your references, and can be customised according to your style.

Let's get into it.

## 1. Setting Up the AI Editor

The first thing I needed was an interface through which I could interact with an AI that could actually work with files on my computer.

I used Claude, specifically [Claude](https://claude.ai/) Code, but you can also explore [ChatGPT Codex](https://chatgpt.com/codex/) or [Google's Antigravity](https://antigravity.google/).

The important thing is that these tools can work at the system level, interact with your local files, and execute the operations required for video editing.

I personally used the Claude desktop application rather than the browser version. For a good video editor, I personally went with [CapCut AI video editor](https://www.editguides.com/).

Once I opened Claude Code, I started a new session and selected a dedicated folder on my computer where I wanted all the editing-related files to be stored.

I created a folder called **AI Editor**.

Think of this folder as the workspace for your AI editor. Everything related to your editing projects will be organised here.

<img width="2560" height="1440" alt="Step 1 - the interface" src="https://github.com/user-attachments/assets/7ee52391-4197-43d6-9a26-a34a6331c3c4" />

Now, you don't need to create dozens of folders manually. You only need three basic folders to get started:

**1. Raw Footage**

This is where you put the original videos you've recorded and want the AI to edit.

**2. References**

This is arguably the most important folder.

Here, you upload videos that represent the kind of editing you want.

For example, you can upload:
- Videos from your favourite YouTubers.
- Your own previously edited videos.
- Specific clips that demonstrate the editing style you like.

And here's a trick that makes the entire setup much more personalised.

Don't just upload reference videos and expect AI to understand everything.

Tell it exactly which timestamps you like.

Maybe you love the motion graphics between 2:10 and 2:30. Perhaps you like the B-roll placement in another video between 5:00 and 5:20.

Mention those timestamps when giving instructions to your AI editor.

This way, it knows exactly which parts of your references to study and what kind of editing techniques you want it to replicate.

<img width="2560" height="1440" alt="It studies your references" src="https://github.com/user-attachments/assets/961e128c-f163-4a0d-8bfd-c78c2b2c754a" />

Instead of giving AI a vague idea of your editing preferences, you're teaching it your actual taste.

**3. Output**

This is where your final edited videos will be saved.

As you continue working, the AI may automatically create additional folders for exports, fonts, guides, and other resources.

You don't need to create all of those yourself.

Just start with Raw Footage, References, and Output.

## 2. Giving Your AI Editor the Right Skills

Now that the basic setup is ready, we need to give our AI editor some skills.

Here's how I like to explain it.

Think of Claude as the brain of your editor.

But having a brain isn't enough. It also needs hands and legs to perform the actual work.

That's where skills come in.

Imagine hiring a chef to prepare Shahi Paneer.

The first time, you taste it and say, "This is good, but there's a little less salt and chilli than I prefer."

The chef makes another attempt.

<img width="2560" height="1440" alt="Think of a chef" src="https://github.com/user-attachments/assets/308f9ec2-f3a3-4def-b4cc-f03e206bbc64" />

You give more feedback, and after a couple of iterations, the chef finally understands your taste.

Eventually, you tell the chef to remember the exact measurements because you want the same taste every time.

That's essentially how AI skills work.

<img width="1920" height="1080" alt="Look at ready made skills at github" src="https://github.com/user-attachments/assets/1b5b06c9-a3c2-4512-8dec-35115e2d1129" />

An AI editor needs to understand several different tasks:

- Transcribing audio.
- Identifying cuts and removing unnecessary pauses.
- Adding B-roll footage.
- Creating text and typography.
- Generating motion graphics.
- Adding sound effects.
- Selecting background music.
- Rendering the final video.

Instead of teaching all these skills from scratch, I used existing repositories available on GitHub.

Some of the tools and skills I used included:

- **[Faster Whisper](https://github.com/SYSTRAN/faster-whisper):** For audio transcription.
- **Video-related editing tools:** For cutting and processing footage.
- **Herc Edit Kit:** For editing rules and style guidance.
- **HyperFrames:** For motion graphics.
- **Claude Video Effects:** For video effects.
- **AirShot:** For sound effects.
- **[FFmpeg](https://www.ffmpeg.org/):** For rendering and exporting the final video.

These are separate tools that help the AI perform different parts of the editing process.

Now, if you're an advanced user, you might wonder why you can't build your own skills.

Of course, you can.

You can open a new session, ask the AI to perform a task, review the output, point out mistakes, and repeat the process until you're satisfied.

Eventually, you can ask it to turn that workflow into a reusable skill.

But that takes time, effort, and additional tokens.

My approach was simple: why reinvent the wheel when people have already built useful tools?

So, I collected the relevant GitHub repository links and gave them to Claude with the instruction to install them as skills.

One important thing: don't just tell it to copy the repositories. Ask it to install them as skills so that it can understand and use their functionality.

Once the installation is complete, Claude creates a file called **CLAUDE.md** inside your project folder.

<img width="2560" height="1440" alt="Download claude" src="https://github.com/user-attachments/assets/3376f173-ff19-4851-adf5-5ce243ae7912" />

And this brings us to the next step.

## 3. The Rulebook: Understanding CLAUDE.md

Think of CLAUDE.md as the rulebook for your AI editor.

It contains information about how the editor should work, which tools it should use, what editing rules it should follow, and how different elements should be handled.

You can open this file and read through it.

You can even ask Claude to explain what's written inside.

But here's where things get interesting.

You can also customise this rulebook.

<img width="1920" height="1080" alt="The rule Book" src="https://github.com/user-attachments/assets/892f150c-6030-435e-8f02-8766d2f51177" />

For example, suppose you like the font and colour combinations used in a particular video.

Maybe you prefer red, white, and purple text. Or perhaps you want a completely different typography style.

You can ask Claude to modify the rules accordingly.

The same applies to motion graphics, text placement, effects, and other editing preferences.

<img width="2560" height="1440" alt="What an editor does" src="https://github.com/user-attachments/assets/48b2b479-6a6f-439a-b0d3-710a107ca830" />

This is what makes the setup personalised.

You're not simply downloading an AI editing workflow and expecting it to produce the same generic output every time.

You're building an editor that follows your preferences.

## 4. What Kind of PC Do You Need?

One important thing to understand is that although Claude and other AI interfaces work through cloud-based models, the actual video processing operations in this workflow use your computer's hardware.

So, your PC specifications matter.

For my workflow, I recommend starting with something around these specifications:

- **Processor:** Intel Core i5, AMD Ryzen 5, or Intel Ultra 5.
- **RAM:** At least 16GB.
- **GPU:** NVIDIA RTX 3050 6GB or higher.

These are the specifications I recommend for this particular workflow, not universal minimum requirements for every AI editing tool.

The time required to generate the final output will depend heavily on your hardware.

A system with lower specifications might take longer, while a more powerful machine can process the same workload faster.

And one more thing: keep your laptop connected to the charger while running these tasks.

Video processing can put considerable pressure on your CPU, GPU, and RAM.

Now that the setup is ready, let's talk about the actual editing process.

## 5. My GTA 6 Video: The Real Editing Experiment

For this experiment, I used a GTA 6-related video that I had previously recorded.

Initially, I tried getting AI to handle the entire editing process.

But I noticed a problem.

AI wasn't consistently understanding my jump cuts.

I speak in a mix of languages and expressions, and sometimes the transcription process struggles to identify exactly what I'm saying.

It occasionally skips words or fails to distinguish between a retake and an intentional pause.

That creates a problem when deciding where to cut.

So, I involved a human editor at this stage.

The original recording was approximately 50–55 minutes long. My teammate went through it and cleaned up the footage, bringing it down to around 16–17 minutes.

We exported that edited footage in 4K at 60 FPS.

I then placed the video inside my Raw Footage folder.

But before asking AI to edit the entire thing, I did one more important thing.

I had already got the opening two to three minutes edited by my human editor.

I used this edited section as an additional reference so the AI could understand the kind of editing I wanted.

<img width="1920" height="1080" alt="Where the work happens" src="https://github.com/user-attachments/assets/176e7650-256d-4203-b556-6386e2ce808c" />

This gave it a practical example of my preferred editing style rather than relying entirely on written instructions.

Once everything was in place, I was ready to give Claude the main prompt.

## 6. The Most Important Part: Writing the Right Prompt

Here's something I learned during this experiment: don't immediately ask AI to edit your entire video.

First, ask it to understand the footage and prepare a complete editing plan.

Why?

Because generating a full video consumes resources and tokens. If the AI misunderstands your requirements and starts editing immediately, you might end up wasting your usage limits on an output you don't even like.

So, I structured my prompt around a few important instructions.

First, I explained that I had already recorded and partially edited the video.

I told Claude where the footage was stored and explained the references I had provided.

Then I asked it to analyse the video and prepare a complete editing plan before beginning the actual editing.

I also included another instruction that I found extremely useful:

**Ask me clarifying questions whenever something is unclear.**

This is something I recommend adding to almost every serious AI workflow.

Think about it.

If you hire a human editor and give them your raw footage, references, and instructions, they won't necessarily start working without asking anything.

They might ask:
- What resolution do you want?
- Should I use AI-generated B-roll?
- Which language should the on-screen text use?
- Do you have a preferred music source?
- Should I follow the reference videos exactly or use them only for inspiration?

Your AI editor should behave in the same way.

If it doesn't understand something, it should ask you rather than make random assumptions.

I also instructed Claude to review its own output and give itself a quality score out of 10.

I specifically told it not to give itself a perfect score automatically.

The idea was to make it identify potential mistakes, review the rendered video, and fix problems before presenting the final output.

Now, one question I often get is: where did I get this prompt?

The answer is that I didn't write it perfectly in one attempt.

<img width="1920" height="1080" alt="The prompt" src="https://github.com/user-attachments/assets/8c25ed60-4a66-4d68-a0b1-4f7c7b154857" />

I experimented with different instructions, discussed the workflow with Claude, answered its questions, and refined the process.

Eventually, I asked Claude to create a reusable prompt based on everything it had learned about my requirements.

That's the prompt I used.

So don't blindly copy a prompt and expect identical results. Understand what each instruction does and modify it according to your needs.

AI works best when you use your own judgement instead of blindly following whatever it produces.

## 7. Claude Asked Me Four Important Questions

After receiving my prompt, Claude didn't immediately start editing.

It came back with four questions.

This was exactly what I wanted.

**Question 1: Is the footage already edited?**

Claude noticed that the video was approximately 16 minutes and 44 seconds long.

It wanted to know whether the footage already contained cuts or whether it needed to identify and remove unnecessary sections.

I told it to proceed with the existing edited footage.

**Question 2: What should the final export settings be?**

I asked for 4K resolution at 60 FPS.

**Question 3: Should it use AI-generated shots?**

This was an important question.

There are two ways to approach B-roll footage.

You can provide your own reference footage, or you can allow AI to generate additional shots.

For the latter, you may need a separate video-generation tool.

In my case, I already had a subscription to Higgsfield, so I could connect it to the workflow.

<img width="1920" height="1080" alt="Using the AI video tool Higgsfield" src="https://github.com/user-attachments/assets/a3d63883-8204-4ac7-ae7f-21765e2e9556" />

Claude itself doesn't automatically have every video-generation capability. It needs access to an appropriate external tool.

You can connect supported services through integrations or connectors.

For example, if you're using Google Flow, you can also use a connected browser workflow to access it, depending on your setup.

<img width="1920" height="1080" alt="Add connector" src="https://github.com/user-attachments/assets/016b3c8d-3aca-4f37-961b-594f018f98c5" />

I included an instruction in my workflow:

**Real footage first, and only a few AI-generated shots.**

This helped maintain a balance between authentic footage and generated visuals.

Of course, external services may require additional subscriptions.

And before spending money on them, calculate whether the overall cost makes sense compared with hiring an editor.

**Question 4: Which language should the on-screen text use?**

I told Claude to use English for all on-screen text.

Once I answered these questions, Claude finally understood what I wanted.

## 8. Why Storyboarding Before Editing Is So Important

After answering the questions, Claude generated a storyboard and a detailed editing plan.

This was one of my favourite parts of the entire workflow.

The storyboard gave me an idea of how the video would look before the actual editing started.

I could see things like:
- Text placement.
- Typography and colours.
- Motion graphics.
- Visual transitions.
- The overall editing direction.

Along with the storyboard, Claude also generated a plan explaining what it had understood from my instructions.

It outlined how it intended to approach the video and what decisions it would make during the editing process.

Why does this matter?

Imagine asking AI to edit an entire 16-minute video without checking its plan.

It might spend hours generating an output that doesn't match your expectations.

You could also end up consuming your daily usage limits and having to wait until the next day to try again.

Storyboarding helps avoid that problem.

<img width="1920" height="1080" alt="Storyboard and the plan" src="https://github.com/user-attachments/assets/112382a0-db08-4e99-90c8-fa5b04fb53bd" />

If you're an experienced editor, you can review the plan and request specific changes.

If you're a beginner, you can simply approve the plan once you're satisfied.

Personally, I would strongly recommend making storyboarding a mandatory step in your workflow.

## 9. The Final Output: 126 Graphics and 763 Sound Effects

Once I approved the storyboard and editing plan, Claude started working on the video.

The original edited footage was approximately 16 minutes and 44 seconds long.

The final edit included:

- **126 graphics**
- **763 sound effects**

These numbers give you an idea of how much work the AI handled.

But the interesting part was that Claude continued interacting with me during the editing process.

It sent several messages and asked for confirmation whenever it needed additional information.

For example, since my reference videos contained background music, Claude asked whether it could use my Epidemic Sound subscription.

I had an active subscription, so I gave it permission.

This is another reason why asking clarifying questions is important.

If you have a music subscription, stock footage subscription, or other paid resources, your AI editor should ask before using them.

You can respond just as you would respond to a human editor.

There's no need to overcomplicate the conversation.

The entire process took approximately four hours to produce the final output.

Now, think about that.

A human editor might spend considerably longer editing a video of this length, depending on its complexity and the editing style.

Here, AI completed most of the editing work in roughly four hours.

But I wasn't ready to upload the video immediately.

There was still one more important step.

## 10. AI Quality Control: Making It Review Its Own Work

Remember the instruction I added about self-evaluation?

That came into play here.

Before presenting the final output, Claude reviewed the edited video again.

It gave itself a score of 9 out of 10.

Since I had instructed it to aim for a score of up to 9.7 rather than automatically awarding itself 10, it identified areas that needed improvement.

It also generated a QA report explaining what it thought was working well and where it noticed potential problems.

<img width="1920" height="1080" alt="Self check and QA report" src="https://github.com/user-attachments/assets/fea5c2b5-e3a7-42de-839b-60c930d8efa0" />

More importantly, it attempted to fix those issues itself.

This additional review process helped improve the final output.

I think this is one of the most important things you can add to any AI-powered production workflow.

Don't just ask AI to complete a task.

Ask it to review the result, identify mistakes, explain what could be improved, and make the necessary corrections.

Of course, that doesn't mean you should trust its quality assessment blindly.

You still need to watch the final video yourself.

And that's exactly what I did.

## 11. Which AI Model Did I Use?

I used two Claude models during this experiment.

Think of different AI models as employees with different strengths.

Some are better at planning and reasoning, while others are better suited to executing tasks efficiently.

I initially used **Claude Fable 5** for planning and creative direction.

It handled the initial analysis, instructions, and decisions about how the video should be edited.

However, its usage limits were consumed relatively quickly.

So I switched to **Claude Opus 5.5** for the remaining work.

<img width="1920" height="1080" alt="Selecting the model to use" src="https://github.com/user-attachments/assets/741fe548-b142-4416-820d-b80c1389dac6" />

I also want to clarify something about subscriptions.

Fable was available through the Max plan I was using, rather than the regular Pro subscription.

But if you're on Pro, you don't necessarily need to upgrade just to experiment with AI editing.

You can also use Opus or Sonnet, depending on availability and your requirements.

The results may differ slightly, but you can still build a functional workflow.

The important thing is to understand what different models offer and choose one according to your workload and budget.

## 12. Why Did I Choose Claude?

Some of you might be wondering why I chose Claude instead of ChatGPT Codex or Google's Antigravity.

A little while ago, I conducted an experiment where I tested Claude, Antigravity, and ChatGPT Codex by asking all three to edit a short-form video.

Claude produced the output I liked the most.

Even the audience noticed the difference and mentioned Claude's editing quality in the comments.

That's why I decided to use Claude for this longer experiment.

It performed well in my earlier testing, and I wanted to see how far I could push it with a more complex editing workflow.

That doesn't mean Claude will always produce the best output for everyone.

Your results will depend on your instructions, reference material, tools, hardware, and the model you choose.

You can download the [free guide](https://drive.google.com/file/d/1-V5Stfv7TxQZszUOxqrXh9Z48VUdEejm/view) from here.

## 13. How Much of the Editing Was Actually Done by AI?

Now comes the question that matters the most.

How much human intervention was involved?

I generally follow what I call the **10-80-10 rule**.

For many short-form editing workflows:

- 10% is my initial planning and direction.
- 80% is handled by AI.
- 10% is final human review and correction.

However, for this long-form video, I had to modify that approach.

I followed a **10-60-30 rule** instead.

Here's how it worked.

**10%: Initial Human Editing**

My teammate first cleaned up the original 50–55-minute recording and brought it down to approximately 16–17 minutes.

This was necessary because AI wasn't consistently identifying the jump cuts and retakes correctly.

**60%: AI Editing**

Once the footage was ready, Claude handled most of the creative editing.

It added graphics, sound effects, text, visual elements, and other editing components based on the references and instructions I had provided.

**30%: Final Human Intervention**

This is where my editor stepped in again.

The AI-generated timeline was not perfect.

In some places, there were too many text animations and lower thirds.

In others, the motion graphics and sound effects felt excessive.

So we manually removed certain elements and restored the original A-roll wherever we felt it worked better.

I also didn't particularly like the background music selected by AI, so my editor replaced it with music that suited the video better.

Another limitation I noticed was camera movement.

AI wasn't consistently understanding where to zoom in, zoom out, or adjust the crop between jump cuts.

These small details matter because they help make a video feel seamless and natural.

Could AI eventually learn to do all of this?

I think it can improve significantly with better references, more detailed instructions, and further iterations.

But right now, human judgement is still important.

And honestly, I don't think we should ignore that.

Automation should make our work faster, not make us careless about the final result.

## 14. Is AI Video Editing Actually Cheaper?

Let's talk about the economics.

Suppose you're a content creator or someone running a video editing agency.

You're already spending money on editors or freelancers.

Could an AI-powered workflow reduce those costs?

Based on the subscription estimates I discussed in my experiment, Claude Pro costs approximately ₹2,400 per month.

Depending on the complexity of the edits and your usage limits, you might be able to edit around 15–25 Reels per month.

For long-form videos, you could potentially manage at least two videos per month with a suitable workflow.

Now compare that with freelance editing costs.

A freelancer might charge approximately ₹1,500–₹3,000 for a long-form video, depending on its length and complexity.

If you need multiple videos every month, the costs can add up.

For someone with a higher editing workload, Claude Max is another option, although it costs considerably more.

In my experience, a Max subscription priced around ₹10,000 per month could potentially support approximately 8–10 long-form videos, depending on the workflow and usage.

These are estimates, not guaranteed editing capacities. Actual output depends on model usage, video complexity, subscriptions to external tools, and the amount of human intervention required.

But the larger point is that AI editing can be a cost-efficient alternative when you have a consistent volume of content to produce.

And remember, you're not limited to video editing.

The same AI setup can potentially help with several other tasks.

## 15. Why You Should Still Learn Basic Video Editing

Here's something I want to emphasise.

Just because you're using AI doesn't mean you should stop learning video editing.

In fact, I would argue that understanding editing fundamentals becomes even more important.

You need to know what makes a good edit.

You should understand concepts such as:

- Fonts and typography.
- Text shadows and animations.
- Lower thirds.
- B-roll placement.
- Motion graphics.
- Sound effects.
- Transitions and cuts.
- Camera zooms and cropping.

Why?

Because if you don't understand these things, you won't know how to explain what is wrong with the AI-generated output.

You need to be able to tell your AI editor:

"The text is too large."

"The lower thirds are appearing too frequently."

"The B-roll doesn't match what I'm saying."

"The sound effects are too loud."

"The zoom transition doesn't feel natural."

The better you understand editing, the better your instructions will become.

And that is what ultimately makes you a better AI editor.

## 16. Who Should Build an AI Video Editor?

I think this workflow can be particularly useful for three types of people.

**Content Creators**

If you're creating videos for your own channel, AI can help you increase your publishing frequency without manually handling every editing task.

For example, if you're currently publishing two long-form videos per week, a more efficient workflow might allow you to increase production capacity.

**Video Editing Agencies**

If you're running an editing agency, AI can help automate repetitive tasks and reduce the time your team spends on certain parts of the production process.

You can focus more on creative direction, client communication, and quality control.

**Freelance Video Editors**

Instead of looking at AI only as competition, you can learn to use it as another tool in your editing workflow.

You can become an AI-powered editor who understands both creative editing and automation.

The opportunity isn't necessarily about replacing every editor.

It's about understanding how to produce better work in less time.

## Final Thoughts: AI Is Your Editor, But You're Still the Director

When I started this experiment, I didn't expect AI to handle so much of a long-form video editing workflow.

But the results were interesting.

With the right skills, reference videos, editing rules, and instructions, I was able to build an AI editor that could handle a significant portion of the work.

The biggest lesson for me was that the quality of your AI output depends heavily on how well you set up the workflow.

You can't just open an AI tool, type "Edit my video," press Enter, and expect a professional result.

You need to give it context.

You need to provide references.

You need to explain your preferences.

You need to review its plan.

And most importantly, you need to check the final output yourself.

I believe the amount of human intervention required will continue to decrease as these tools improve.

But for now, my approach is simple:

Let AI handle the repetitive and time-consuming work, while humans focus on creative decisions and quality.

Because at the end of the day, the goal isn't just to produce more videos.

It's to produce better videos, more efficiently.

And that's exactly what I'm trying to build.
