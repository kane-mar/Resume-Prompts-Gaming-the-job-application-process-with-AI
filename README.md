# Resume Prompts: Gaming the job application process with AI

*© 2025 Kane Mar. This work is openly licensed via **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**.*

## What is this?

A series of AI prompts to help you prepare you're create targetted resumes when applying for jobs.

## Why this?

Because I believe recruitment is broken. Companies of all sizes are using AI to help in recruitment. I believe that this does more harm than good. Let me explain.

Let's consider how companies find candidates to hire. They'll take a job description and pass it to HR, who will format it and put the companies values and mission around the job description. They then advertise the job so that it gets seen.

Candidates will then reply to that job post … a lot of candidates. The economy is weak at the moment and that means there are a lot of candidates waiting for a job post on LinkedIn. And, as soon as that email arrives they shoot off an application. Modern tools have made this process easier than ever and any attractive job post is likely to receive a significant number of applications. I've seen some jobs receive in the order of 300 applications in a week.

Back at the company they're receiving applications and in order to manage the volume of work they use a Applicant Tracking System (ATS). These systems record the the application and trace them throughout the hiring process, keeping track of emails, interviews, notes etc. ATS systems have been "adding value" over the last decade by introducing fuctionality that will filter resumes for keywords, job experience, past employers etc. This has been greatly aided by AI systems.

This paper was written when I started seeing job posts written by AI. So, jobs posts are being written by AI, which are then posted and replied to by candidates that have taylored their resumes using AI. This will be entered into an AI enhance ATS to help identify the most optimize resume.

It's an arms race.

If a candidate does not optimize their resume they don't stand a chance. The resume just simply won't be seen regardless of how good they are. So, learning how to optimize your resume has become a necessary skill.

**Edit: AI hiring systems have been shown to be self-preferencing i.e. they have a preference for resumes writing by AI. The numbers are significant** ... "The bias against human-written resumes is particularly substantial, with self-preference bias ranging from 67% to 82% across major commercial and open-source models." 
Ref: <https://arxiv.org/abs/2509.00462>

## 1. Tools that you'll need.

All the the different tools work. There are pros and cons to each of them, but they all work. The one's that I've personally experimented with include ChatGPT (OpenIA), Gemini (Google), DeepSeek, Qwen (Alibaba), as well as a whole number of different models from Meta (Facebook) and public domain models through HuggingFace.

Paid accounts are easier to work with. They allow you to create project folders that you can come back to and use over and over. You don't have to use a paid account, but it'll may your life easier. My current LLM of choice is Gemini which I personally think is fantastic. Here's my advice: Choose the model that you're currently comfortable with … whatever you're using now is fine.

And, here's a quick summary of the pros and cons of each of the different models. You can read it now if you choose to do so, or you can come back to it at a later time, but don't let all this information stop you. Move to the next section if this is overwhelming.

### File Formats.

The file format of choice for AI systems is Markdown (and json, but for our purposes json is not very helpful). It's a very simple text based format that has less styling information and more structural information. ATS systems love md files.

If you submit a resume as a pdf file, the very first thing that ATS systems will do is take the pdf file and parse the information out. The md format makes it very easy for AI systems to do this reliably even if the you convert the md file into a pdf file.

Other elements that are frequently included on resumes such as photos, and design elements\
do not work well with ATS systems. If you're new to md, there are a number of online tools your can use such as <https://stackedit.io/> and [https://dillinger.io](https://dillinger.io/)

I personally use Zettlr, and previously Obsidian. Both are free desktop apps.

## 2. One shot prompt

I get better results breaking down the process into multiple steps. I perfer to see the intermediate results and make adjustments as I go along. The rest of the paper walks through each of the steps to create a customer resume for each job postion.

Not everyone feels the same way and some just want one single prompt that does everything. For those people, here's a one shot prompt that you can modify, copy and paste into any AI chat.

```text
You are an experienced recruitment and HR specialist with deep expertise in Applicant Tracking Systems (ATS), modern resume standards, and role-specific optimisation. I have attached my current resume for reference.

Please rewrite my resume so that it is fully aligned with the requirements, expectations, and competencies typically associated with the  job advertisement provided at the end of this prompt. You must ensure that all content remains strictly accurate and based only on my existing experience—do not add new roles, qualifications, or achievements that do not already exist in my resume.

When tailoring the resume to this target role, please:
– Highlight the skills, strengths, and achievements that are most relevant
– Rewrite bullet points using action-oriented, impact-driven language
– Emphasise transferable skills that demonstrate suitability for the role
– Reorder or restructure sections to strengthen alignment with industry expectations
– Optimise the wording to include ATS-friendly keywords
– Remove redundant or less relevant details that do not support this target role
– Maintain a clear, modern, professional formatting style suitable for ATS parsing

Produce the final resume as a clean, well-structured Markdown file, ensuring clear hierarchy, consistent section formatting, and a strong professional tone.

Job Advertisement:\
\<Paste Job Ad Here>"
```

## 3. You're first draft

In all likelihood you've got some old resume's and job descriptions lying around. These are the perfect place to start. We'll take what you've currently got an use that to generate a new modern resume. You'll need to attach all the information to a chatGPT conversation, and then generate a new resume using the following prompt.

```text
You are an experienced recruitment and HR specialist with deep expertise in Applicant Tracking Systems (ATS), modern resume design, and role-specific optimisation. I have attached my current resume for reference.

Please rewrite my resume to improve its clarity, structure, formatting, keyword optimisation, and alignment with current best practices for ATS screening and professional presentation. Ensure all information remains strictly accurate and based solely on my existing experience—do not invent or add new roles, responsibilities, achievements, or qualifications that are not already present.

When rewriting the resume, please:
– Strengthen language using action-oriented, results-focused phrasing
– Organise content using a clean, modern structure suitable for ATS parsing
– Emphasise relevant skills, achievements, and impact using quantifiable examples where possible
– Optimise keywords based on the job titles, industries, and competencies implied by my experience
– Maintain neutrality while improving readability and professional tone
– Remove redundancies and highlight the most compelling aspects of my background

Produce the final resume as a well-formatted Markdown file that preserves strong hierarchy, consistent sectioning, and a professional layout.
```

Check the resulting file and be sure to chech for any hallucinations. Most AI systems are much less likely to hallucinate than just a few years ago, but it can happen so take the time to proof read the output.

This newly re-written resume is you're default resume. It's the base version of the following steps. If someone asks you for a resume, and you don't have the time to create a custom response, then this should be the version of the resume you're comfortable sending.

## 4. Explore alternatives persona's.

Usually when applying for a job, most candidates are pretty comfortable doing a who range of different things; many of these are variations of a theme. It could be different roles, different job titles, even different technologies. It's worth exploring these variations to give you a larger pool to search from.

So, first we need to have a better understanding of the different roles. And, if these roles are of interest to you, you can then use these different job titles in your job search engine.

Here's the prompt.

```text
You are an experienced career advisor. I have attached my resume for reference. My current job title is \<Job Title>. I believe I could be a strong candidate for the following three alternative roles: \<Alternative Job Title #1>, \<Alternative Job Title #2>, and \<Alternative Job Title #3>.

For each of these roles, please create a distinct and detailed persona representing the ideal candidate. Each persona should include:
– A one-paragraph narrative summarizing the candidate’s core attributes, strengths, motivations, and professional value
– The key technical and transferable skills expected for someone excelling in that role
– Typical career background or pathways that lead to this position
– Core behavioural traits, working style, and mindset associated with high performers in that role
– Any industry-specific knowledge or domain expertise typically required
– The high-level career goals or ambitions this ideal candidate is likely to pursue

Please ensure the personas are clear, realistic, and suitable for guiding resume tailoring, interview preparation, and career planning.
```

Bonus prompt:

```text
Based on your understanding of my experience, skills, and industry background, please suggest two additional job roles that would be well-suited to my profile. For each suggested role, include:
– A brief explanation of why you believe it fits my background
– The key transferable skills that support this match
– Any relevant industry trends that make this role a viable option
– A short paragraph describing how my existing experience could be positioned to appeal to hiring managers for that role
```

## 5. Creating a targetted resume.

Now that we have a clean version of your resume and an understanding of the different attributes several different roles, we're in a position to generate a targetted resume for a specific job posting.

Job postings have a list of responsibilities (things involved in doing the job), and a list of attributes (education, experience, qualifications etc) that they're looking for. These are the things that the ATS system is using as a filter. In order to have your resume pass to the next level, your resume must first been seen to meet these requirements. This next prompt generates a version of your resume that targetted specifically at a given job post.

Copy the entire job posting from LinkedIn (or whichever job site you use) and paste it to the end of the following prompt.

```text
Please rewrite my resume so that it is strongly aligned with the requirements, responsibilities, and selection criteria of the job advertisement provided at the end of this prompt. Ensure all content remains factual and based entirely on my existing experience. Emphasize the skills, achievements, and strengths that directly match the job ad. Adapt the language to reflect the terminology used in the posting, and structure the resume so it presents me as a compelling and relevant candidate for this specific role. Produce the final version in a clear, modern, ATS-friendly format.

Job Advertisement:\
\<Paste Job Ad Here>
```

## 6. The cover letter

Many job posts also ask for a cover letter. This can be trick because recruiting departments use cover letters as a catch all filter. Some look for personality, some look for professionalism, some look for cultural signals and some look for ambition. Getting it wrong in the cover letter can blow your chances. It's a guessing game.

I personally really, really dislike "professional" cover letters because they seem disingenuous. At the same time, I don't have a better alternative. So I've always defaulted to something that's professional, factual and concise.

Here's the prompt:

```text
You are an expert career writer and recruitment specialist. Please write a  professional, cover letter tailored to the job advertisement provided at the end of this prompt. The cover letter should be concise, persuasive, and aligned with modern hiring expectations.

Use only factual information based on my resume and do not invent experience, qualifications, or claims I have not provided. Emphasize my most relevant skills, achievements, and strengths in relation to the job ad, and clearly articulate why I am a strong fit for the role.

Write the cover letter in a confident, polished tone, structured with:
– A strong opening paragraph establishing context and interest
– A middle section connecting my experience to the role’s requirements
– A brief paragraph demonstrating cultural fit or alignment with the company’s mission or values (if identifiable from the job ad)
– A professional closing with a clear call to action

Format the final cover letter as a clean, well-organised Markdown file suitable for submission.

Job Advertisement:
\<Paste Job Ad Here>"
```

## Was this written by AI?

*"This is not just a commentary on AI overuse in the corperate workplace – it's a manifesto that humans are not numbers!"*

How would you rate my AI impersonation? Pretty good, huh? The only part of this article that's been created/processed by AI are the prompts. They've really been tuned as best I can tune them. Everything else; the bad grammar, any spelling mistakes, etc. were all created by a human.
