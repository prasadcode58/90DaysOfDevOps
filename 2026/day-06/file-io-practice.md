# Day 06/90 – Linux Fundamentals: Read and Write Text Files

**Objective:** Practice basic file creation, writing, appending, and reading using Linux commands.

## 1. Create and Write to a File

```bash
echo "Hi There" > notes.txt
echo "Today is day 06 of 90 Day DevOps Challenge" >> notes.txt
cat notes.txt
```

**Output:**
```text
Hi There
Today is day 06 of 90 Day DevOps Challenge
```

**Observation:** `>` creates a file or overwrites its existing content, while `>>` appends text without overwriting previous content.

## 2. Append and Display Text Using `tee`

```bash
echo "What else to say ? Nothing ig...Bye!" | tee -a notes.txt
```

**Output:**
```text
What else to say ? Nothing ig...Bye!
```

**Observation:** `tee -a` appends text to the file and displays it in the terminal at the same time.

## 3. Read the Complete File

```bash
cat notes.txt
```

**Output:**
```text
Hi There
Today is day 06 of 90 Day DevOps Challenge
What else to say ? Nothing ig...Bye!
```

**Observation:** `cat` displays the complete contents of the text file.

## 4. Read the First Two Lines

```bash
head -n 2 notes.txt
```

**Output:**
```text
Hi There
Today is day 06 of 90 Day DevOps Challenge
```

**Observation:** `head -n 2` displays the first two lines of the file.

## 5. Read the Last Two Lines

```bash
tail -n 2 notes.txt
```

**Output:**
```text
Today is day 06 of 90 Day DevOps Challenge
What else to say ? Nothing ig...Bye!
```

**Observation:** `tail -n 2` displays the last two lines of the file.

---

**Key takeaway:** File read and write operations are useful for managing logs, configuration files, and scripts in DevOps.
