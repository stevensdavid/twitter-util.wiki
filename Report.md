- [Report for assignment 3](#report-for-assignment-3)
  - [Project](#project)
  - [Onboarding experience](#onboarding-experience)
  - [Complexity](#complexity)
    - [floor](#floor)
      - [Branches](#branches)
    - [continue](#continue)
      - [Branches](#branches-1)
    - [parse](#parse)
      - [Branches](#branches-2)
    - [raise](#raise)
    - [detach](#detach)
      - [Branches](#branches-3)
    - [Other functions](#other-functions)
      - [resizeIfNeeded](#resizeifneeded)
      - [ipToOptionInt](#iptooptionint)
        - [Branches](#branches-4)
      - [setInterruptHandler](#setinterrupthandler)
        - [Branches](#branches-5)
      - [collect](#collect)
        - [Branches](#branches-6)
      - [Buf.equals](#bufequals)
        - [Branches](#branches-7)
  - [Coverage](#coverage)
    - [Tools](#tools)
    - [DIY](#diy)
    - [Evaluation](#evaluation)
    - [Coverage improvement](#coverage-improvement)
  - [Refactoring](#refactoring)
    - [floor](#floor-1)
      - [plan](#plan)
    - [raise](#raise-1)
      - [Branches](#branches-8)
    - [parse](#parse-1)
    - [continue (David Stevens)](#continue-david-stevens)
      - [Plan](#plan-1)
      - [Cost](#cost)
      - [Performed refactoring](#performed-refactoring)
    - [detach (Felix Luthman)](#detach-felix-luthman)
      - [Plan](#plan-2)
  - [Pull request](#pull-request)


# Report for assignment 3

## Project

Name: **Twitter Util**

URL: https://github.com/twitter/util/tree/master

This project includes a wide range of idiomatic, small, general purpose utility tools used for the Twitter platform.

## Onboarding experience

> Did it build and run as documented?

Yes.
    
> See the assignment for details; if everything works out of the box,
there is no need to write much here. If the first project(s) you picked
ended up being unsuitable, you can describe the "onboarding experience"
for each project, along with reason(s) why you changed to a different one.

> How easily can you build the project? Briefly describe if everything worked as documented or not:
   * > Did you have to install a lot of additional tools to build the software?
     * We only had to install a Scala compiler. A wrapper script was provided in the repository that would handle installation of the `sbt` build tool.

   * > Were those tools well documented?
     * The only relevant external tool is `sbt`, which is very well documented and has an intuitive API.

   * > Were other components installed automatically by the build script?
     * Yes. `sbt` abstracted away all dependency management.

   * > Did the build conclude automatically without errors?
     * The build passed without errors.
    
   * > How well do examples and tests run on your system(s)?
     * All tests executed successfully without need of modification. 


We also investigated a number of other projects. 
The following had difficulties concerning the build process: 
- lodash, a utility library for JavaScript. The package list was not complete, which has been an acknowledged bug in the software for more than half a year.
- moshi, a utility to parse JSON in java. Problems compiling the project. 
- licia, a utility library for JavaScript. There was no clear script for automated testing.
- coala, a Python linter for various languages. Dependencies were not correctly listed in the requirements file, so it would not execute the test suite.
- scipy, a utility library for Python. It had dependencies within both C and Fortran that were difficult to configure. (30 min+)

The following were deemed too large, resulting in extremely long test execution times:
- guava, a utility library for Java. Tests took around fifteen minutes.
- sympy, a utility library for Python. Tests were aborted after half an hour...


## Complexity
Lizard reports the following:



```
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
    4653    317  14929      0    4835 empty@21-4855@./com/twitter/util/Local.scala
      55     24    428      2      60 slice@425-484@./com/twitter/io/Buf.scala
      82     23    759      2     127 write@48-174@./com/twitter/io/Buf.scala
      41     18    283      2      41 collect@136-176@./com/twitter/util/Config.scala
      34     15    242      1      41 link@852-892@./com/twitter/util/Promise.scala
      39     15    187      1      44 equals@556-599@./com/twitter/io/Buf.scala
      29     14    168      1      36 parse@225-260@./com/twitter/util/Duration.scala
      10     14    122      1      11 floor@224-234@./com/twitter/util/Time.scala
      29     13    235      1      35 raise@574-608@./com/twitter/util/Promise.scala
      33     11    221      0      40 read@103-142@./com/twitter/io/Pipe.scala
      25     11    217      1      32 detach@608-639@./com/twitter/util/Promise.scala
      27     11    212      0      29 prepare@63-91@./com/twitter/concurrent/Broker.scala
      17     11    188      1      22 continue@819-840@./com/twitter/util/Promise.scala
      33     11    177      3      37 process@500-536@./com/twitter/io/Buf.scala
      29     11    175      1      33 updateIfEmpty@786-818@./com/twitter/util/Promise.scala
      32     11    171      0      39 read@20-58@./com/twitter/io/FutureReader.scala
      35     11    157      0      57 allow@319-375@./com/twitter/concurrent/AsyncMeter.scala
      19     11    155      1      26 forwardInterruptsTo@549-574@./com/twitter/util/Promise.scala
      27     10    202      2      31 fail@181-211@./com/twitter/io/Pipe.scala
      16     10    168      2      23 setInterruptHandler@510-532@./com/twitter/util/Promise.scala
      16     10     94      1      22 factor@37-58@./com/twitter/util/StorageUnit.scala
      34      9    273      2      37 register@192-228@./com/twitter/util/Event.scala
      29      9    185      2      32 fastConcat@1296-1327@./com/twitter/io/Buf.scala
      24      9    152      2      31 executeBatch@137-167@./com/twitter/util/BatchExecutor.scala
      19      9    118      1      23 flip@229-251@./com/twitter/util/Activity.scala
      21      9    113      1      30 equals@669-698@./com/twitter/io/Buf.scala
      32      8    208      1      39 ipToOptionInt@32-70@./com/twitter/util/NetUtil.scala
      21      8    141      1      35 resizeIfNeeded@275-309@./com/twitter/io/BufByteWriterImpl.scala
      11      8    139      1      20 *@375-394@./com/twitter/util/Duration.scala
      29      8    131      2      36 fail@171-206@./com/twitter/concurrent/AsyncQueue.scala
      21      8    124      0      29 drain@134-162@./com/twitter/concurrent/AsyncQueue.scala
      16      8    122      1      19 rmElem@43-61@./com/twitter/concurrent/Broker.scala
      21      8    120      0      31 poll@69-99@./com/twitter/concurrent/AsyncQueue.scala
      24      8    114      0      36 acquire@119-154@./com/twitter/concurrent/AsyncSemaphore.scala
      21      8    108      1      22 ipv4DecimalToInt@70-91@./com/twitter/util/NetUtil.scala
      23      8    100      1      36 offer@99-134@./com/twitter/concurrent/AsyncQueue.scala
      11      8     93      1      11 apply@2093-2103@./com/twitter/util/Future.scala
      18      8     82      0      28 quoteC@65-92@./com/twitter/conversions/StringOps.scala
      11      8     79      1      15 *@394-408@./com/twitter/util/Duration.scala
```

| Function                                          | Person 1   | Person 2   | CCN<sub>person 1</sub> | CCN<sub>person 2</sub> | Lizard | NLOC |
| ------------------------------------------------- | ---------- | ---------- | ---------------------- | ---------------------- | ------ | ---- |
| floor@224-234@./com/twitter/util/Time.scala       | Felix      | Tommy      | 13                     | 13                     | 14     | 10   |
| continue@819-840@./com/twitter/util/Promise.scala | Meng-Jin   | David      | 11                     | 11                     | 11     | 17   |
| parse@225-260@./com/twitter/util/Duration.scala   | Meng-Jin   | Kristoffer | 7                      | 2                      | 14     | 29   |
| raise@574-608@./com/twitter/util/Promise.scala    | David      | Tommy      | 13                     | 13                     | 13     | 29   |
| detach@608-639@./com/twitter/util/Promise.scala   | Kristoffer | Felix      | 7                      | 11                     | 11     | 25   |

### floor
```scala
/**
 * Rounds down to the nearest multiple of the given duration.  For example:
 * 127.seconds.floor(1.minute) => 2.minutes.  Taking the floor of a
 * Time object with duration greater than 1.hour can have unexpected
 * results because of timezones.
 */
def floor(increment: Duration): This = (this, increment) match {
  case (num, ns) if num.isZero && ns.isZero => ops.Undefined
  case (num, ns) if num.isFinite && ns.isZero =>
    if (num.inNanoseconds < 0) ops.Bottom else ops.Top
  case (num, denom) if num.isFinite && denom.isFinite =>
    ops.fromNanoseconds((num.inNanoseconds / denom.inNanoseconds) * denom.inNanoseconds)
  case (self, n) if n.isFinite => self
  case (_, _) => ops.Undefined
}
```
1. What are your results for ten complex functions?
   * Did all tools/methods get the same result?
      * Lizard got 14 CCN, while both Tommy and Felix hand calculations got 13 CCN. 
   * Are the results clear?
     * Somewhat clear, they are close to the Lizard tool. It is worth noting that both Tommy and Felix also drew the graphs by hand and they are prone to error. (Both graphs are included in the report.)
2. Are the functions just complex, or also long?
   * The floor function was not that long only 9 rows long. However, the code was quite compact, containing multiple decision points for each line of code. When converted to simple if else branching it scoped to around 30 lines of code.
3. What is the purpose of the functions?
      *  Rounds down to the nearest multiple of the given duration.
4. Are exceptions taken into account in the given measurements?
   * There are no exception handling in this funcation.
5. Is the documentation clear w.r.t. all the possible outcomes?
   * The documentation is quite straightforward, not a lot to miss incorporate. There is really no need for documenting each branch.

![Felix graph](felix_floor.jpg)
![Tommy graph](tommy_floor.jpg)

#### Branches
- Both the time(`num`) and duration(`ns`) is 0
  - Time is undefined 
- The time is finite, and the duration is 0
  - The time in nano second is below zero
    - Time is set to a value smaller than any other time
    - Time is set to a value larger than any other time (infinity)
- The normal case where both values are finite and non zero
  - Time is the nearest multiple of the given duration (`denom`)
- `self` is infinite and `n` finite
  - Time is `self`, i.e. infinite
- Default case
  - Time is undefined

### continue
```scala
@tailrec
protected final def continue(k: K[A]): Unit = state match {
  case waitq: WaitQueue[A] =>
    if (!cas(waitq, WaitQueue(k, waitq)))
      continue(k)
  case s: Interruptible[A] =>
    if (!cas(s, new Interruptible(WaitQueue(k, s.waitq), s.handler, s.saved)))
      continue(k)
  case s: Transforming[A] =>
    if (!cas(s, new Transforming(WaitQueue(k, s.waitq), s.other)))
      continue(k)
  case s: Interrupted[A] =>
    if (!cas(s, new Interrupted(WaitQueue(k, s.waitq), s.signal)))
      continue(k)
  case v: Try[A] /* Done */ => k.runInScheduler(v)
  case p: Promise[A] /* Linked */ => p.continue(k)
}
```
1. What are your results for ten complex functions?
   * Did all tools/methods get the same result?
      * Lizard got 11 CCN, and both Meng-Jin and David also got 11 CCN in hand calculations.
   * Are the results clear?
      * Yes, because hand calculations meet Lizard's result. 
2. Are the functions just complex, or also long?
   * This function is only seventeen lines of codes. However, it contains six conditions and within each condition, there is also condition to analyze. Those conditions lead to high complexity.
2. What is the purpose of the functions?
   * This function is for analyzing whether a promise can be continued to process.
3. Are exceptions taken into account in the given measurements?
   * There is no exception handling in this function.
4. Is the documentation clear w.r.t. all the possible outcomes?
   * There is no documentation regarding the intended handling of each possible state. It is clear to see what is happening by reading the code, but it is never described textually.

![Mengjin graph](mengjin_continue.jpg)
![David's graph](continue-dstevens.png)

#### Branches
- state is `WaitQueue`. This means that the Promise is queued.
  - The state has changed while the promise has been waiting
    - In this case, we continue sleeping by recursively calling continue
  - The state has not changed while the promise has been waiting
    - In this case, we wake up by changing state to WaitQueue and exiting the 
      function
- state is `Interruptible`. This means that the Promise is unsatisfied and has
  a interrupt handler attached to it.
  - The state has changed while the promise has been waiting
    - In this case, we continue sleeping by recursively calling continue
  - The state has not changed while the promise has been waiting
    - In this case, we wake up by changing state to WaitQueue and exiting the 
      function
- state is `Transforming`. This means that the Promise is unsatisfied and 
  forwards interrupts to another Promise.
  - The state has changed while the promise has been waiting
    - In this case, we continue sleeping by recursively calling continue
  - The state has not changed while the promise has been waiting
    - In this case, we wake up by changing state to WaitQueue and exiting the 
      function
- state is `Interrupted`. This means that the Promise is unsatisfied and has
  been interrupted by some signal.
  - The state has changed while the promise has been waiting
    - In this case, we continue sleeping by recursively calling continue
  - The state has not changed while the promise has been waiting
    - In this case, we wake up by changing state to WaitQueue and exiting the 
      function
- state is `Try`. This means that the Promise has been satisfied and has a 
  result. We run the callback function.
- state is `Promise`. This means that the Promise is linked to another Promise.
  We try to continue execution of the other Promise.

### parse
```scala
/**
 * Parse a String representation of a duration. This method will
 * parse any duration generated by Duration.toString.
 *
 * The format is either one of the special values, or non-empty
 * sequence of durations. Each duration is a sign, an integer, a
 * dot, and a unit. The unit may be plural or singular. The parser
 * will ignore whitespace around signs and at the beginning and end.
 * (That is, it accepts "1.second + 1.minute" and " 1.second ".)
 * It's permissible to omit the sign before the first duration.
 *
 * The special values are "Duration.Top", "Duration.Bottom" and
 * "Duration.Undefined".
 *
 * The parser is case-insensitive.
 *
 * @throws RuntimeException if the string cannot be parsed.
 */
def parse(s: String): Duration = {
  val ss = s.toLowerCase
  ss match {
    case FullDurationRegex(_*) =>
      SingleDurationRegex.findAllIn(ss).matchData.zipWithIndex map {
        case (m, i) =>
          val List(signStr, numStr, unitStr, special) = m.subgroups
          val absDuration = special match {
            case "top" => Top
            case "bottom" => Bottom
            case "undefined" => Undefined
            case _ =>
              val u = nameToUnit.get(unitStr) match {
                case Some(t) => t
                case None => throw new NumberFormatException("Invalid unit: " + unitStr)
              }
              Duration(numStr.toLong, u)
          }

          signStr match {
            case "-" => -absDuration

            // It's only OK to omit the sign for the first duration.
            case "" if i > 0 =>
              throw new NumberFormatException("Expected a sign between durations")

            case _ => absDuration
          }

        // It's OK to use reduce because the regex ensures that there is
        // at least one element
      } reduce { _ + _ }
    case _ => throw new NumberFormatException("Invalid duration: " + s)
  }
}
```
1. What are your results for ten complex functions?
   * Did all tools/methods get the same result?
     * Lizard got 14, but Meng-Jin got 7 and Kristoffer got 2 in hand calculations.
   * Are the results clear?
     * Not really clear because our hand calculations differ a lot from Lizard's result.
2. Are the functions just complex, or also long?
   * The function is complex in the sense that there is a lot of pattern matching, but it is also quite long (55 lines).
2. What is the purpose of the functions?
   * The purpose of the function is to parse a String into a Duration object.
3. Are exceptions taken into account in the given measurements?
   * Exceptions are take into account since there are three branches that generate exceptions.
4. Is the documentation clear w.r.t. all the possible outcomes?
   * The documentation is not clear when it comes to all possible outcomes, it takes a bit of effort to understand
     what all pattern matching does.

![Mengjin graph](mengjin_parse.jpg)
![Kristoffer's graph](krisgun_parse.jpg)

#### Branches
- case FullDurationRegex: checks if the inputted string matches the regex 
  - case "top": Checks if the Duration is of the special value Top
  - case "bottom": Checks if the Duration is of the special value Bottom
  - case "undefined": Checks if the Duration is of the special value Undefined
  - case _: handles the case when the Duration is not of a special value
    - case Some(t): checks if the unit is one of the specified "timeUnits"
    - case None: throws an Exception when an invalid unit is in the input String
  - case "-": checks if the sign is a "-" then sets the Duration to negative
  - case "" if i > 0: if this is not the first part of the inputed String then there has to be a sign part of the sub-string.
  - case _: the default case which makes the Duration positive 

- case _: Throws Exception when string doesn't match regex 

### raise
```scala
@tailrec final def raise(intr: Throwable): Unit = state match {
  case waitq: WaitQueue[A] =>
    if (!cas(waitq, new Interrupted(waitq, intr)))
      raise(intr)

  case s: Interruptible[A] =>
    if (!cas(s, new Interrupted(s.waitq, intr))) raise(intr)
    else {
      if (!UseLocalInInterruptible)
        s.handler.applyOrElse(intr, Promise.AlwaysUnit)
      else {
        val current = Local.save()
        if (current ne s.saved)
          Local.restore(s.saved)
        try s.handler.applyOrElse(intr, Promise.AlwaysUnit)
        finally Local.restore(current)
      }
    }

  case s: Transforming[A] =>
    if (!cas(s, new Interrupted(s.waitq, intr))) raise(intr)
    else {
      s.other.raise(intr)
    }

  case s: Interrupted[A] =>
    if (!cas(s, new Interrupted(s.waitq, intr)))
      raise(intr)

  case _: Try[A] /* Done */ => () // nothing to do, as its already satisfied.

  case p: Promise[A] /* Linked */ => p.raise(intr)
}
```

1. What are your results for ten complex functions?
   * Did all tools/methods get the same result?
     * Lizard got 13, and so did both group members.
   * Are the results clear?
     * The results, while initially difficult to calculate due to the large number of branches, were clear.
2. Are the functions just complex, or also long?
    * It is filled with branches, but not extremely long. The complexity is therefore very dense.
3. What is the purpose of the functions?
   * The function signals to the producer of the future value that the creator of the promise is no longer interested in the value that is being created. It therefore provides a way to cancel a Promise.
4. Are exceptions taken into account in the given measurements?
   *  Yes and no. It seems like the group members have used slightly different techniques to produce the graphs. Where one has counted the try/finally as a branching point, the other hasn't.
5. Is the documentation clear w.r.t. all the possible outcomes?
    * The documentation does not describe the implementation of the function, and as such does not write anything about the different cases that are being handled. It simply states that the function raises the throwable as an interrupt to the producer, without describing how. It does however specify that the latest interrupt will win if multiple interrupts are raised. 

![David's graph](raise-dstevens.png)
![Tommy's graph](tommy_raise.jpg)

### detach
```scala
@tailrec protected[Promise] final def detach(k: K[A]): Boolean = state match {
  case waitq: WaitQueue[A] =>
    if (!cas(waitq, waitq.remove(k)))
      detach(k)
    else
      waitq.contains(k)

  case s: Interruptible[A] =>
    if (!cas(s, new Interruptible(s.waitq.remove(k), s.handler, s.saved)))
      detach(k)
    else
      s.waitq.contains(k)

  case s: Transforming[A] =>
    if (!cas(s, new Transforming(s.waitq.remove(k), s.other)))
      detach(k)
    else
      s.waitq.contains(k)

  case s: Interrupted[A] =>
    if (!cas(s, new Interrupted(s.waitq.remove(k), s.signal)))
      detach(k)
    else
      s.waitq.contains(k)

  case _: Try[A] /* Done */ => false

  case p: Promise[A] /* Linked */ => p.detach(k)
}
```
1. What are your results for ten complex functions?
   * Did all tools/methods get the same result?
      * The lizard tool got the result 11, which is the same as Felix. Kristoffer got the result 7, however, while looking at the graph he drew it was very similar to the one Felix drew, with the distinction of taking recursive calls to detach into consideration. This means that the calculation should yield the same results given that recursion would be ignored.  
   * Are the results clear?
      * Yes, since they all yielded similar results. There was also a large number of matches and if/else statements in the function, which should yield a high CCN. 
2. Are the functions just complex, or also long?
   * The code in itself isn't long, but has a high density of decision points, meaning that the complexity is high. 
2. What is the purpose of the functions?
   * The purpose of the function is to return a boolean if an attached promise is successfully detached. 
3. Are exceptions taken into account in the given measurements?
   * The function does not deal with exceptions
4. Is the documentation clear w.r.t. all the possible outcomes?
   * No, there is very limited documentation for this function

![Old detach](old-detach-felix.jpg)
![Kristoffer's detach](krisgun_detach.jpg)

#### Branches
- state is `WaitQueue`. This means that the Promise is queued.
  - Try to detach the promise
    - If unsuccessfull (notice the negation), retry detach
    - Else return whether or not the promise is still in the queue 
- state is `Interruptible`. This means that the Promise is unsatisfied and has
  a interrupt handler attached to it.
  - Try to detach the promise
    - If unsuccessfull (notice the negation), retry detach
    - Else return whether or not the promise is still in the queue 
- state is `Transforming`. This means that the Promise is unsatisfied and 
  forwards interrupts to another Promise.
  - Try to detach the promise
    - If unsuccessfull (notice the negation), retry detach
    - Else return whether or not the promise is still in the queue 
- state is `Interrupted`. This means that the Promise is unsatisfied and has
  been interrupted by some signal.
  - Try to detach the promise
    - If unsuccessfull (notice the negation), retry detach
    - Else return whether or not the promise is still in the queue 
- state is `Try`. This means that the Promise has been satisfied and has a 
  result. We run the callback function.
- state is `Promise`. This means that the Promise is linked to another Promise.
  We try to detach the other Promise.

### Other functions

#### resizeIfNeeded

```scala
private[this] def resizeIfNeeded(requiredRemainingBytes: Int): Unit = {
    val funcName = "resizeIfNeeded"
    CoverageChecker.initialize(funcName, 6)
    if (requiredRemainingBytes > underlying.remaining) {
      CoverageChecker.reached(funcName, 0)
      var size: Int = underlying.array.length

      val written = size - underlying.remaining

      val requiredSize: Int = written + requiredRemainingBytes

      // Check to make sure we won't exceed max buffer size
      if (requiredSize < 0 || requiredSize > MaxBufferSize) {
        CoverageChecker.reached(funcName, 1)
        throw new OverflowException(
          s"maximum dynamic buffer size is $MaxBufferSize." +
            s" Insufficient space to write $requiredRemainingBytes bytes"
        )
      }


      // Increase size of the buffer by 50% until it can contain `requiredBytes`
      while (requiredSize > size && size > 0) {
        CoverageChecker.reached(funcName, 2)
        size = (size * 3) / 2 + 1
      }

      // If we've overflowed by increasing the size, scale back to `requiredSize`.
      // We know that we can still fit the current + new bytes, because of
      // the requiredSize check above.
      if (size < 0 || requiredSize > MaxBufferSize) {
        CoverageChecker.reached(funcName, 3)
        size = requiredSize
      } else {
        CoverageChecker.reached(funcName, 4)
      }


      // Create a new underlying buffer
      val newArr = new Array[Byte](size)
      System.arraycopy(underlying.array, 0, newArr, 0, written)
      underlying = new FixedBufByteWriter(newArr, written)
    } else {
      CoverageChecker.reached(funcName, 5)
    }
  }
```

Create a new underlying buffer if `requiredRemainingBytes` will not
fit in the current underlying buffer. The size of the buffer is increased
by 50% until current and new bytes will fit. If increasing the size causes
the buffer size to overflow, but the contents will still fit in `MaxBufferSize`,
the size is scaled back to `requiredSize`.

```scala 
if (requiredRemainingBytes > underlying.remaining) 
```
Checks if the requiredRemainingBytes will not fit in the current underlying buffer.
```scala 
if (requiredSize < 0 || requiredSize > MaxBufferSize) 
```
Checks if the byte size if not nagative value or that it is bigger then max integer (2147483647).
```scala 
while (requiredSize > size && size > 0)
```
Trys resize the buffer if it is smallar then the requiredSize.
```scala 
if (size < 0 || requiredSize > MaxBufferSize)
```
If increasing the size causes the buffer size to overflow, but the contents will still fit in MaxBufferSize,
the size is scaled back to requiredSize.

#### ipToOptionInt
```scala
  def ipToOptionInt(ip: String): Option[Int] = {
    // Fast IPv4 address to integer.  This is fast because it avoids split,
    // regular expressions, and String.toInt, which can throw an exception.
    val funcName = "ipToOptionInt"
    CoverageChecker.initialize(funcName, 8)
    val dot1 = ip.indexOf('.')
    if (dot1 <= 0) {
      CoverageChecker.reached(funcName, 0)
      return None
    }
    val dot2 = ip.indexOf('.', dot1 + 1)
    if (dot2 == -1) {
      CoverageChecker.reached(funcName, 1)
      return None
    }
    val dot3 = ip.indexOf('.', dot2 + 1)
    if (dot3 == -1) {
      CoverageChecker.reached(funcName, 2)
      return None
    }
    val num1 = ipv4DecimalToInt(ip.substring(0, dot1))
    if (num1 < 0) {
      CoverageChecker.reached(funcName, 3)
      return None
    }
    val num2 = ipv4DecimalToInt(ip.substring(dot1 + 1, dot2))
    if (num2 < 0) {
      CoverageChecker.reached(funcName, 4)
      return None
    }
    val num3 = ipv4DecimalToInt(ip.substring(dot2 + 1, dot3))
    if (num3 < 0) {
      CoverageChecker.reached(funcName, 5)
      return None
    }
    val num4 = ipv4DecimalToInt(ip.substring(dot3 + 1))
    if (num4 < 0) {
      CoverageChecker.reached(funcName, 6)
      return None
    }
    CoverageChecker.reached(funcName, 7)
    Some((num1 << 24) | (num2 << 16) | (num3 << 8) | num4)
  }
```

The purpose of this function is to parse a `String` representing an IP Address and returning the Integer representation for it, if there is one.

##### Branches
- if there is no first dot (`"."`) in the `String`, return `None`
- if there is no second dot (`"."`) in the `String`, return `None`
- if there is no third dot (`"."`) in the `String`, return `None`
- if the section of the `String` from idx `0` to idx `dot1` does not corresond to a number larger than 0 return `None`
- if the section of the `String` from idx `dot1` to idx `dot2` does not corresond to a number larger than or equal to 0 return `None`
- if the section of the `String` from idx `dot2` to idx `dot3` does not corresond to a number larger than or equal to 0 return `None`
- if the section of the `String` from idx `dot3` to the end of the `String` does not corresond to a number larger than or equal to 0 return `None`
- return the `Integer` representation for the IP Address

#### setInterruptHandler
```scala
/**
  * (Re)sets the interrupt handler. There is only
  * one active interrupt handler.
  *
  * @param f the new interrupt handler
  */
@tailrec
final def setInterruptHandler(f: PartialFunction[Throwable, Unit]): Unit = state match {
  case waitq: WaitQueue[A] =>
    if (!cas(waitq, new Interruptible(waitq, f, Local.save())))
      setInterruptHandler(f)

  case s: Interruptible[A] =>
    if (!cas(s, new Interruptible(s.waitq, f, Local.save())))
      setInterruptHandler(f)

  case s: Transforming[A] =>
    if (!cas(s, new Interruptible(s.waitq, f, Local.save())))
      setInterruptHandler(f)

  case s: Interrupted[A] =>
    f.applyOrElse(s.signal, Promise.AlwaysUnit)

  case _: Try[A] /* Done */ => // ignore

  case p: Promise[A] /* Linked */ => p.setInterruptHandler(f)
}
```
The method should set the interrupt handler of a Promise to the given function.

##### Branches
- We match the state of the promise
  - The promise is queued
    - If the state has been changed while sleeping, we retry
    - If the state has not been changed, we change the state to be an Interruptible with the specified handler.
  - The promise is Interruptible
    - If the state has been changed while sleeping, we retry
    - If the state has not been changed, we change the state to be an Interruptible with the specified handler. This will replace the old handler.
  - The promise is Transforming.
    - If the state has been changed while sleeping, we retry
    - If the state has not been changed, we change the state to be an Interruptible with the specified handler.
  - The promise is Interrupted.
    - We apply the interrupt handler to the interrupt that is waiting to be handled.
  - The promise is finished (Try). We do nothing
  - The promise is Promise. We apply the interrupt handler to the linked promise.

#### collect
```scala
def collect(prefix: String, config: Config[_]): Unit = {
  if (!alreadyVisited.contains(config)) {
    alreadyVisited += config
    val nullaryMethods = config.getClass.getMethods.toSeq filter { _.getParameterTypes.isEmpty }
    val syntheticTermNames: Set[String] = {
      val configSymbol = mirror.reflect(config).symbol
      val configMembers = configSymbol.toType.members
      configMembers.iterator.collect {
        case symbol if symbol.isTerm && symbol.isSynthetic =>
          symbol.name.decodedName.toString
      }.toSet
    }
    for (method <- nullaryMethods) {
      val name = method.getName
      val rt = method.getReturnType
      if (name != "required" &&
        name != "optional" &&
        !syntheticTermNames.contains(name) && // no loops, no compiler generated methods!
        interestingReturnTypes.exists(_.isAssignableFrom(rt))) {
        method.invoke(config) match {
          case Unspecified =>
            buf += (prefix + name)
          case specified: Specified[_] =>
            specified match {
              case Specified(sub: Config[_]) =>
                collect(prefix + name + ".", sub)
              case Specified(Some(sub: Config[_])) =>
                collect(prefix + name + ".", sub)
              case _ =>
            }
          case sub: Config[_] =>
            collect(prefix + name + ".", sub)
          case Some(sub: Config[_]) =>
            collect(prefix + name + ".", sub)
          case _ =>
        }
      }
    }
  }
}
```
The purpose of this function is to be a helper method that collects all missing 
fields in the overarching `missingValues` function that is supposed to check if
any fields marked as `Required` are unspecified. This is part of the `Config` 
class.

##### Branches
- The config has already been handled. The method should exit.
- The config has not already been handled.
  - If the symbol that is a member of the configuration is a term and synthetic,
    it is added to the set `syntheticTermNames`. This is done to identify all 
    members that should be handled specially.
  - The nullary methods are iterated over (including fields). 
    - The name is not required, optional, has not been visited before, and has a
      non-trivial return type
      - We match on the result of invoking the method
        - The result is unspecified. This means that the field is missing. It
          should be added to the outer buffer of missing fields.
        - The result is specified
          - We match on the type of value
            - The value is a specified subconfig. We recurse to the subconfig.
            - The value is a specified subconfig that has been wrapped in a 
              monad. We unwrap it and recurse to the subconfig.
            - Else, we ignore it.
        - The result is a subconfiguration. We recurse to the subconfig.
        - The value is a specified subconfig that has been wrapped in a 
          monad. We unwrap it and recurse to the subconfig.
        - Else, we ignore it.
  -  Else we continue to the next member

#### Buf.equals
This method has one parameter of an Any data type, returns a Boolean and is used to compare two different Bufs with each-other. If they are equal to each other then a value of true will be returned and false if not. It can be considered complex since it has quite a lot of if statements and instances of pattern matching.

#####  Branches
- case otherBuf: if the two Bufs has the same length then match
  - case Composite: matches on Composite
    - if (buf.get(byteIdx) != otherB.get(otherByteIdx)): if the bytes of the two different Bufs differ then return false
  - case_: default match if not Composite
- case_: if the two Bufs has different lengths then return false

## Coverage

### Tools
> Document your experience in using a "new"/different coverage tool.
> 
> How well was the tool documented? Was it possible/easy/difficult to
> integrate it with your build environment?

We used codecov.io as it is what was used by Twitter in the source repository.
It was well documented and had an easy startup process, with clear and simple
integration towards Travis CI. This was made even easier for us in particular,
as Twitter had already set up a Travis configuration file. The integration that
was necessary was therefore strictly on the codecov.io website, authorizing it
as a GitHub app.

However, the tool was a bit flakey. On nearly ever PR, codecov reported coverage
changes in files that were not touched by the PR. This is very strange, and we
have not been able to diagnose why this is the case.

### DIY

> Show a patch (or link to a branch) that shows the instrumented code to
> gather coverage measurements.
> 
> The patch is probably too long to be copied here, so please add
> the git command that is used to obtain the patch instead:

`git show 4c68e38ffa5eee891e206a296ab8aef2cb82a22b` to see the tool itself, 
`git diff develop...code-coverage` to see the complete diff.

> What kinds of constructs does your tool support, and how accurate is
> its output?

It supports any construct where a statement can be inserted. This means that it
does not support for instance the Scala ternary operator, as it requires that
the branches contain a single statement. The output is completely accurate to
a given execution. 

Supported constructs include, but are not limited to:
- if/else
- try/catch
- match: case
- while
- recursive execution
- for-loops
  
### Evaluation

1. How detailed is your coverage measurement?
It is quite rudimentary, as it only prints a list of the branches and whether or not they were reached during execution of the tests. However, for what it's worth, it does quite clearly show which branches are managed to be reached, and it corresponds quite well to the external tool (`codecov`) that we used as well. It does, however, have a couple of problems which will be documented below. 


2. What are the limitations of your own tool?
One of the limitations of our tool is that we decided to keep our tests and the print showing the total coverage in function in the corresponding testFile for each of the functions (i.e. if a function in `Promise.scala` was to be tested, that test, as well as the print of the coverage of the function would reside in `PromiseTest.scala`). This led to issues for functions tested in tests outside of the designated testFile, as the order of tests ran then would matter. For example, if branch `6` in a function in `Promise.scala` wasn't reached from a test inside of `PromiseTest.scala`, but from a test in `otherTest.scala`, then our tool wouldn't neccessarily catch that.    


3. Are the results of your tool consistent with existing coverage tools?

### Coverage improvement

Show the comments that describe the requirements for the coverage.
1. [Add test case for 'case None' in parse in util/Duration.scala](https://github.com/stevensdavid/twitter-util/issues/28)
2. [Add test case for 'case "" if i > 0' in parse in util/Duration.scala](https://github.com/stevensdavid/twitter-util/issues/26)
3. [Add test coverage for case dot3 == -1 in ipToOptionInt](https://github.com/stevensdavid/twitter-util/issues/49)
4. [Add test coverage for case dot2 == -1 in ipToOptionInt](https://github.com/stevensdavid/twitter-util/issues/48)
5. [Add test case for case of exabytes in StorageUnit.factor](https://github.com/stevensdavid/twitter-util/issues/45)
6. [Add test case for `Some` method invoke result in Config.collect](https://github.com/stevensdavid/twitter-util/issues/29)
7. [Add test case for default case in Config.collect](https://github.com/stevensdavid/twitter-util/issues/30)
8. [Add test case for Interruptible in setInterruptHandler](https://github.com/stevensdavid/twitter-util/issues/31)
9. [Add test coverage for case Promise[A] in setInterruptHandler](https://github.com/stevensdavid/twitter-util/issues/32)
10. [Add test case for resizeIfNeeded in io.BufByteWriterImpl.scala](https://github.com/stevensdavid/twitter-util/issues/59)

Report of old coverage: [Link](https://codecov.io/gh/stevensdavid/twitter-util/tree/develop/util-core/src/main/scala/com/twitter)

Report of new coverage: [Link](https://codecov.io/gh/stevensdavid/twitter-util/tree/tests/util-core/src/main/scala/com/twitter)

Test cases added:


1. [[feat] Add test for method parse in util/Duration.scala](https://github.com/stevensdavid/twitter-util/commit/182a3c89854d55f37721887d967091dcdffe72ba)
2. [[feat] Add test to method parse in /util/Duration](https://github.com/stevensdavid/twitter-util/commit/2728d13f64fdf44c4e620df8474b481da04da4a3)
3. [[feat] Add test for dot3==-1 in iptoOptionInt](https://github.com/stevensdavid/twitter-util/commit/17ef1962cc327e2383ea6ea0c598fd4c12b57aa7)
4. [[feat] Add test for dot2==-1 in ipToOptionInt](https://github.com/stevensdavid/twitter-util/commit/a9bd6e49ba19e3d2355519bf029206d4fdc2d92e)
5. [[feat] Add test case for case exabyte in StorageUnit.factor](https://github.com/stevensdavid/twitter-util/commit/d6aa7011effa05e2a101898465b9f56c4e00d64f)
6. [[feat] Add test for Some case in Config.collect](https://github.com/stevensdavid/twitter-util/commit/285059171099d80cc9dc8830b3974c5ce177900f)
7. [[feat] Add test of default case in Config.collect](https://github.com/stevensdavid/twitter-util/commit/6706b95546cae6796093308c9b5d472e9e75b57e)
8. [[feat] Add test of Interruptible interrupt handlers](https://github.com/stevensdavid/twitter-util/commit/62ae67c5531ad95ff198efa2ebecaf035844aeba)
9. [[feat] Add test for case Promise in setInterruptHandler](https://github.com/stevensdavid/twitter-util/commit/f59057e9ee67548c511b3786d285fe3333e48b7b)
10. [[feat] Add test case for resizeIfNeeded in io.BufByteWriterImpl.scala](https://github.com/stevensdavid/twitter-util/commit/a00073fdef7aa3faabb8386b323017076423e1eb)

`git diff develop...code-coverage`

## Refactoring

### floor
The floor function in its current state is:
```scala
/**
 * Rounds down to the nearest multiple of the given duration.  For example:
 * 127.seconds.floor(1.minute) => 2.minutes.  Taking the floor of a
 * Time object with duration greater than 1.hour can have unexpected
 * results because of timezones.
 */
def floor(increment: Duration): This = (this, increment) match {
  case (num, ns) if num.isZero && ns.isZero => ops.Undefined
  case (num, ns) if num.isFinite && ns.isZero =>
    if (num.inNanoseconds < 0) ops.Bottom else ops.Top
  case (num, denom) if num.isFinite && denom.isFinite =>
    ops.fromNanoseconds((num.inNanoseconds / denom.inNanoseconds) * denom.inNanoseconds)
  case (self, n) if n.isFinite => self
  case (_, _) => ops.Undefined
}
```
#### plan
There are lots of condition matching in this function. In order to reduce the complexity, it is necessary to refactor this function by splitting the condition matching in each "case" into new functions outside the original one. Besides, splitting seperated functions for condition matching can help users to know what is the purpose of the condition. For example, in the condition that num.isZero and ns.isZero, the signature of the seperated function can be "zeroTime" to show the meaning and purpose of this condition. This can increase readability of this function. The potential drawback is that parameters of seperated functions need to be passed every time when the floor function is called, this may lead to extra memory usage.

### raise
```scala
  @tailrec final def raise(intr: Throwable): Unit = state match {
    case waitq: WaitQueue[A] =>
      if (!cas(waitq, new Interrupted(waitq, intr)))
        raise(intr)

    case s: Interruptible[A] =>
      if (!cas(s, new Interrupted(s.waitq, intr))) raise(intr)
      else {
        if (!UseLocalInInterruptible)
          s.handler.applyOrElse(intr, Promise.AlwaysUnit)
        else {
          val current = Local.save()
          if (current ne s.saved)
            Local.restore(s.saved)
          try s.handler.applyOrElse(intr, Promise.AlwaysUnit)
          finally Local.restore(current)
        }
      }

    case s: Transforming[A] =>
      if (!cas(s, new Interrupted(s.waitq, intr))) raise(intr)
      else {
        s.other.raise(intr)
      }

    case s: Interrupted[A] =>
      if (!cas(s, new Interrupted(s.waitq, intr)))
        raise(intr)

    case _: Try[A] /* Done */ => () // nothing to do, as its already satisfied.

    case p: Promise[A] /* Linked */ => p.raise(intr)
  
```

The function raise uses pattern matching as a first braching tool then rely on if statments. The orginal CCN is 13. By extracting line 682-693 (bellow "case s: Interruptible[A]") to its own function would decrase the edges from 40 down to 30 and the nodes from 28 to 21. The new CCN at this point wolud be 10. Furthermore same procedure can be used for line 696-699 (bellow "case s: Transforming[A]"). The end result wolud be 24 edges and 19 nodes making a CCN of 7. Lowring the CCN by 46%.

#### Branches
- state is `WaitQueue`. This means that the Promise is queued.
  - The state has changed while sleeping
    - `raise` is retried with the new state
  - The state has not been changed while sleeping
    - The state is updated to Interrupted
- state is `Interruptible`. This means that the Promise has an interrupt 
  handler.
  - The state has been changed while sleeping
    - `raise` is retried with the new state
  - The state has not been changed while sleeping.
    - The state is updated to Interrupted
    - The Promise should not use the old local variables in the interrupt handler.
      The interrupt handler is then applied.
    - The Promise should use the old local variables in the interrupt handler.
      - The local variables have changed since the promise was created
        - The old local variables are restored
        - The interrupt handler is applied
        - The new local variables are restored
      - The local variables have not changed since the promise was created
        - The interrupt handler is applied
- state is `Transforming`. This means that the Promise forwards interrupts.
  - The state has been changed while sleeping.
    - `raise` is retried with the new state
  - The state has not been changed while sleeping
    - The state is updated to Interrupted
    - The interrupt is passed to the other Promise for handling
- state is `Interrupted`. This means that an exception has been handled.
  - The state has been changed while sleeping
    - `raise` is retried with the new state
  - The state has not been changed while sleeping
    - The state is updated to Interurpted, but with the new signal.
- state is `Try`. This means that the Promise is done.
  - Nothing is done.
- state is `Promise`. This means that the Promise is linked to anothe Promise.
  - The interrupt is passed to the other Promise.

### parse
Since there is a lot of pattern matching in this method, some of the code could be broken down into smaller pieces. The first part of my plan would be to refactor lines 235 to 255. This part matches against the type of unit, either special values as they are called or units of time such as: days, hours, minutes and so on. This matching could be placed in a separate method. The second part of the plan would be to refactor the matching for the signStr (lines 257 - 274). This part of the code determines if the unit of time should be negative, positive or if a sign is missing. Doing all this would result in that the parse method would be easier to understand. 

Plan for refactoring complex code:

Estimated impact of refactoring (lower CC, but other drawbacks?).

Carried out refactoring (optional)

git diff ...

### continue (David Stevens)
The continue function in its current state is:
```scala
@tailrec
protected final def continue(k: K[A]): Unit = state match {
  case waitq: WaitQueue[A] =>
    if (!cas(waitq, WaitQueue(k, waitq)))
      continue(k)
  case s: Interruptible[A] =>
    if (!cas(s, new Interruptible(WaitQueue(k, s.waitq), s.handler, s.saved)))
      continue(k)
  case s: Transforming[A] =>
    if (!cas(s, new Transforming(WaitQueue(k, s.waitq), s.other)))
      continue(k)
  case s: Interrupted[A] =>
    if (!cas(s, new Interrupted(WaitQueue(k, s.waitq), s.signal)))
      continue(k)
  case v: Try[A] /* Done */ => k.runInScheduler(v)
  case p: Promise[A] /* Linked */ => p.continue(k)
}
```
#### Plan
The largest unnecessary increase in complexity for the function is the if-statements inside the different cases. An easy way to lower the complexity would be to break out the logic within each case into separate functions, which would abstract away the handling. Recalling the old control flow graph,
![Old control flow](continue-dstevens.png)
we would with this modification remove four nodes and eight edges, leading to a reduction of complexity of 4. This would therefore result in a complexity of 7 instead of 11, which is a 36% decrease.

#### Cost
However, this change would arguably make the code less legible. In order to maintain type safety, you would probably have to add match statements with a single case to each of the handling functions. This would be unnecessarily verbose. Further, the original function is quite short, and does not really suffer from being too long to grasp. Separating the cases into different functions is likely to just make it harder to follow the logic, and clutter the namespace of the Promise object. There would also be a slight performance cost in the form of function call overhead, but this is mostly trivial.

#### Performed refactoring
`git diff develop...dstevens-refactoring`

### detach (Felix Luthman)
The function in its current state is:
```scala
 @tailrec protected[Promise] final def detach(k: K[A]): Boolean = state match {
    case waitq: WaitQueue[A] =>
      if (!cas(waitq, waitq.remove(k)))
        detach(k)
      else
        waitq.contains(k)

    case s: Interruptible[A] =>
      if (!cas(s, new Interruptible(s.waitq.remove(k), s.handler, s.saved)))
        detach(k)
      else
        s.waitq.contains(k)

    case s: Transforming[A] =>
      if (!cas(s, new Transforming(s.waitq.remove(k), s.other)))
        detach(k)
      else
        s.waitq.contains(k)

    case s: Interrupted[A] =>
      if (!cas(s, new Interrupted(s.waitq.remove(k), s.signal)))
        detach(k)
      else
        s.waitq.contains(k)

    case _: Try[A] /* Done */ => false

    case p: Promise[A] /* Linked */ => p.detach(k)
  }
```

#### Plan
One easy way to decrease the complexity of this function is to refactor the if/else statements after each matching case, which could be isolated into separate functions instead. This could be done for the cases involving `waitq: WaitQueue[A]`, `s: Interruptible[A]`, `s: Transforming[A]` and `s: Interrupted[A]`. Each of the cases would reduce the CNN by 1, so the new CNN would be 7, which would be a reduction by 36%. One could argue that this change might not really be necessary, and instead would hurt the readability of the code. The graph below shows how the flow would look like after refactoring, and can be compared to the graph found in the decription of detach under the complexity header. 
Old:
![Old detach](old-detach-felix.jpg)
New:
![new detach](new-detach-felix.jpg)

## Pull Request
The link for the proposed pull request to the original repo is: [Link](https://github.com/twitter/util/pull/265)

