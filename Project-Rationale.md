_Unlike the rest of the project's documentation, this page is bound to feature subjective and opinionated elements. This is why it is written in first person._

This project is a GPL-licensed Ada 2012 reimplementation of the codes featured in Numerical Recipes, 3rd edition.

**Why GPL \:**
Basically because I believe in copyleft and do not work for free. If you want to use my code in your work, I do not ask for money, but rather demand that you release the corresponding work under a copyleft license as an alternate form of retribution.

**Why Ada \:**
Because that is a wonderful programming language, in my opinion, whose community I consequently want to help. In my view, Ada is pretty much the only safe and modern programming language that is simultaneously suitable for large-scale, low-level, and high-performance software development. This view of mine is motivated in no small part by the superiority of its low-level abilities, implementation efficiency, generics, type system, code modules, robustness against user error, and tasking support with respect to alternatives.

**Why Ada 2012 \:**
Because this important update to the Ada language makes going back to older releases painful, much in the same way that C++11 was a long overdue update to C++98. For example, new expressions and aspect specifications dramatically improve code clarity, as does contract programming support (which also improves the bug-hunting abilities of Ada in the way).

**Why Numerical Recipes \:**
Numerical Recipes, or NR for short, is the most frequently recommended book on numerical methods world-wide. It is easy to understand why, as it manages the difficult task of simultaneously being very good from a pedagogical point of view, and very comprehensive. Thus, programmers getting started in numerical computing will usually turn to NR to cut their metaphorical teeth, and this makes it important to have an implementation of the NR codes available for other languages in order to prove their suitability for scientific computing.

**Why a reimplementation \:**
As of its 3rd edition, the NR book solely features C++ code. C++ is not Ada, nor can it be trivially translated to idiomatic Ada code. So if we want Ada NR-ish code snippets, a reimplementation is in order. Moreover, although the NR book is excellent, its codebase has dubious licensing practices (why should I pay for codes of which I own a printed copy?) and equally dubious coding style (the 80s have called, they want their consonant-less identifiers and single-letter variable names back). These are further grounds for rewrite.

**Why the 3rd edition \:**
Because that is the one I happen to own, and the latest available at the time of writing (2015).