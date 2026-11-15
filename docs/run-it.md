# Run Kuyruk yourself, step by step

You don't need to know how to program. You will copy a few commands into a window and press Enter. The whole thing runs on your own computer, and nothing is sent anywhere.

Kuyruk starts in **demo mode**. That means it uses a pretend AI that answers with the same waiting times the real one had when I measured it. So you don't need to install any AI, and everything works straight away.

## 1. Install Docker Desktop

**Docker** is a free program that runs other programs in sealed boxes called **containers**, so they work the same on every computer. Kuyruk needs it.

Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) and download Docker Desktop for your computer.

- **On a Mac**, there are two downloads, one for Apple chip and one for Intel chip. To find out which one you have, click the Apple menu in the top left corner of the screen and choose **About This Mac**. If the line called **Chip** says Apple, take the Apple chip download. If there is a line called **Processor** that says Intel, take the Intel chip download. Open the file you downloaded and drag Docker into your Applications folder.
- **On Windows**, run the installer and keep the suggested options. Docker Desktop may ask you to turn on **WSL 2** (a part of Windows that Docker needs) and to restart your computer. Say yes and restart.

Open Docker Desktop. The first time, it asks you to accept its terms. You can skip signing in.

**How to tell it is running.** A small whale icon appears at the top of your screen on a Mac, or at the bottom right on Windows. In the Docker Desktop window, the bottom left corner says **Engine running** in green. Leave Docker Desktop open while you use Kuyruk.

## 2. Get the code

Pick one of these two ways.

**The easy way is a ZIP file.** At the top of this page on GitHub, click the green **Code** button, then **Download ZIP**. Find the file in your Downloads folder and open it (double-click on a Mac, or right-click and choose **Extract All** on Windows). You now have a folder called `kuyruk-main`. Inside it, possibly one level further down, is a file called `compose.yaml`. The folder that holds that file is the one you need.

**The developer way is git.** If you already use git, run this, then use the new `kuyruk` folder:

```
git clone https://github.com/adarpalaoglu/kuyruk.git
```

## 3. Open a terminal in that folder

A **terminal** is a window where you type commands instead of clicking.

- **On a Mac**, press Command and Space together, type `Terminal` and press Enter.
- **On Windows**, click the Start button, type `PowerShell` and press Enter.

Now tell the terminal to work inside Kuyruk's folder. Type `cd` and a space. Don't press Enter yet. Then drag the folder from step 2 (the one that holds `compose.yaml`) into the terminal window. Its location appears after `cd`. Now press Enter.

To check you are in the right place, type this and press Enter:

```
docker compose config --services
```

You should see four names, `db`, `api`, `worker` and `web`. If you see an error that mentions `no configuration file`, you are in the wrong folder. Try the drag again with the folder one level further in.

## 4. Start Kuyruk

Type this and press Enter:

```
docker compose up
```

Lots of lines scroll past. The first time, Docker downloads what it needs (a couple of hundred megabytes) and builds Kuyruk on your computer. That takes a few minutes, depending on your internet connection. Later starts take seconds.

It is ready when the lines slow down and you see a line that starts with `worker-1` and ends with `started.` Leave this window open, because closing it stops Kuyruk.

## 5. Open Kuyruk in your browser

Open your web browser and go to this address:

```
http://localhost:8080
```

You should see the Welcome page, shown in the [README](../README.md). Here is a good first visit.

1. Click **Try it yourself** and create an account. The username needs at least 3<!--s:username_min_length--> characters, using English letters, digits and the _ sign (no Turkish letters). The password needs at least 8<!--s:password_min_length--> characters. The account only exists on your computer.
2. A short guide appears. Click **Use sample reviews**, then **Send**. That sends 100<!--n:samples_count--> made-up Turkish product reviews to be summarised.
3. Watch the job work. Each dot is one review.
4. Click **Simulate a crash**. The worker stops dead, like a power cut. A few seconds later another worker notices, takes over, and a grey notice tells you nothing was lost.
5. When it is done, click **See results** to see each review next to its summary. In demo mode the "summary" is simply the review's first few words with "Demo:" in front, so you can tell which belongs to which.
6. Open **The experiments** in the top menu to read what each experiment found.

## 6. Stop it

Go back to the terminal window and press Control (not Command) and C together. Wait until you get your prompt back (the place where you can type again). Then type this and press Enter:

```
docker compose down
```

That removes the running containers. Your account and jobs are kept for next time. To start again later, open a terminal in the same folder (step 3) and run `docker compose up` again.

To remove everything, including all accounts and jobs, use this instead:

```
docker compose down -v
```

## If something goes wrong

- **`Cannot connect to the Docker daemon`, or `error during connect`.** Docker Desktop isn't running. Open it, wait until it says **Engine running**, and try again.
- **`command not found: docker`, or `'docker' is not recognized`.** Docker Desktop isn't installed yet, or the terminal was opened before it was. Close the terminal, open a new one, and go back to step 3.
- **`port is already allocated`, or `address already in use`.** Another program on your computer already uses one of the ports Kuyruk needs. A **port** is like a door number on your computer. Kuyruk uses `8080` for the web pages, `8000` for the API and `5432` for the database. The usual cause is a database program called Postgres that is already installed and running on your computer, which also uses `5432`. Quit that program. Then run `docker compose down`, and after that `docker compose up` again. (Running only `docker compose up` again isn't enough, because the failed start leaves a broken container behind.) Another cause is an earlier copy of Kuyruk that is still running. Go to its folder and run `docker compose down` there.
- **The page doesn't load.** Kuyruk isn't ready yet. Wait until the terminal stops scrolling, then reload the page. The very first start is the slow one.
- **The first start seems very slow.** That's normal. Docker downloads a couple of hundred megabytes the first time. Later starts are quick.
- **Something else.** Press Control (not Command) and C in the terminal, run `docker compose down`, then `docker compose up` again. If it still fails, copy the last red lines from the terminal into a [GitHub issue](https://github.com/adarpalaoglu/kuyruk/issues).

## The real AI, for developers

Demo mode needs nothing else. To use the real AI, install [Ollama](https://ollama.com) on the Mac itself (not in Docker), download the model with `ollama pull gemma4:e4b`, then copy `.env.example` to `.env` and fill it in as that file explains (`DEMO_MODE=false`, `AI_BACKEND=ollama`, a real `JWT_SECRET` and `POSTGRES_PASSWORD`). Run `docker compose up` again.
