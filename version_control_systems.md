# Version Control Systems (VCS)

## What a VCS does

- **Keeps versions** – saves snapshots of the code over time, so you can go back to any earlier version
- **Tracks changes** – records *who* changed *what*, *where* (which files and lines) and *when*
- **Supports teamwork** – lets several people work on the same code and combine their changes safely

## Two kinds of VCS

### 1. Centralised (e.g. SVN)

- One **central server** holds the repository and its full history
- Each developer has a **working copy** of the files on their own PC
- **Commits go straight to the server**; checkouts come from the server
- Problems:
  - Needs a **network connection** to commit, check out or see history
  - **Single point of failure** – if the server is down, nobody can commit; if it's lost, the history may be lost
  - Harder to manage as projects and teams grow

### 2. Distributed (e.g. Git)

- Every developer has a **full copy of the repository**, including all history, on their own machine
- Work happens locally: **commits, branches and history need no network**
- A **remote repository** (e.g. on GitHub) is the shared copy the team agrees on
- **Push** sends your local commits to the remote; **pull** brings others' commits down to you
- **Branches** are separate lines of work (e.g. a new feature) that can later be merged back
- Advantages:
  - Work offline; only push and pull need a network
  - **No single point of failure** – every clone is a full backup
  - Fast, because most operations are local

## How changes move in Git

```drawio width=727
<mxfile>
  <diagram id="lK2hjrRaggFIu5YtDTUO" name="Page-1">
    <mxGraphModel dx="899" dy="916" grid="1" gridSize="10" guides="1" tooltips="0" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="_S8eMo8ylAHS20a1Yu8U-0" />
        <mxCell id="_S8eMo8ylAHS20a1Yu8U-1" parent="_S8eMo8ylAHS20a1Yu8U-0" />
        <UserObject label="" mermaidData="{&#xa;  &quot;data&quot;: &quot;flowchart LR\n    A[Working Directory \n    (Uncommited File)] --&gt; B[Staging/Index\n    (Tracked File)] --&gt; C[Git Local Repo \n    (Committed File)] --&gt; D[GitHub Repo \n    (Remote File)]&quot;,&#xa;  &quot;config&quot;: null&#xa;}" id="MfG5D6IRNrwEE1fq7dbP-0">
          <mxCell connectable="0" parent="_S8eMo8ylAHS20a1Yu8U-1" style="group;transparentBounds=1;editIcon=1;lockedGroup=0;groupPadding=10;" vertex="1">
            <mxGeometry as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Working Directory&#xa;(Uncommited File)" mermaidId="n:A" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Working Directory&#xa;(Uncommited File)" id="_S8eMo8ylAHS20a1Yu8U-2">
          <mxCell parent="MfG5D6IRNrwEE1fq7dbP-0" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="194" x="-32" y="10" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Staging/Index&#xa;(Tracked File)" mermaidId="n:B" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Staging/Index&#xa;(Tracked File)" id="_S8eMo8ylAHS20a1Yu8U-3">
          <mxCell parent="MfG5D6IRNrwEE1fq7dbP-0" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="159" x="233" y="10" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="Git Local Repo&#xa;(Committed File)" mermaidId="n:C" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="Git Local Repo&#xa;(Committed File)" id="_S8eMo8ylAHS20a1Yu8U-4">
          <mxCell parent="MfG5D6IRNrwEE1fq7dbP-0" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="183" x="463" y="10" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="GitHub Repo&#xa;(Remote File)" mermaidId="n:D" mermaidBaseStyle="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" mermaidBaseValue="GitHub Repo&#xa;(Remote File)" id="_S8eMo8ylAHS20a1Yu8U-5">
          <mxCell parent="MfG5D6IRNrwEE1fq7dbP-0" style="html=1;whiteSpace=wrap;strokeWidth=1;fillColor=light-dark(#ECECFF,#1f2020);strokeColor=light-dark(#9370DB,#cccccc);fontColor=light-dark(#333333,#cccccc);fontFamily=Trebuchet MS,Verdana,Arial,sans-serif;fontSize=16;" vertex="1">
            <mxGeometry height="73" width="157" x="735" y="10" as="geometry" />
          </mxCell>
        </UserObject>
        <UserObject label="add" mermaidId="e:A-&gt;B#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;" mermaidBaseValue="" id="_S8eMo8ylAHS20a1Yu8U-6">
          <mxCell edge="1" parent="MfG5D6IRNrwEE1fq7dbP-0" source="_S8eMo8ylAHS20a1Yu8U-2" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;" target="_S8eMo8ylAHS20a1Yu8U-3">
            <mxGeometry relative="1" as="geometry">
              <Array as="points" />
            </mxGeometry>
          </mxCell>
        </UserObject>
        <UserObject label="" mermaidId="e:B-&gt;C#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;" mermaidBaseValue="" id="_S8eMo8ylAHS20a1Yu8U-7">
          <mxCell edge="1" parent="MfG5D6IRNrwEE1fq7dbP-0" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);" target="_S8eMo8ylAHS20a1Yu8U-4">
            <mxGeometry relative="1" as="geometry">
              <Array as="points" />
              <mxPoint x="392" y="41.91" as="sourcePoint" />
            </mxGeometry>
          </mxCell>
        </UserObject>
        <mxCell id="jch8oofR5kdE_jP178nP-4" connectable="0" parent="_S8eMo8ylAHS20a1Yu8U-7" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;" value="commit" vertex="1">
          <mxGeometry relative="1" x="-0.2676" y="-2" as="geometry">
            <mxPoint as="offset" />
          </mxGeometry>
        </mxCell>
        <UserObject label="" mermaidId="e:C-&gt;D#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;" mermaidBaseValue="" id="_S8eMo8ylAHS20a1Yu8U-8">
          <mxCell edge="1" parent="MfG5D6IRNrwEE1fq7dbP-0" source="_S8eMo8ylAHS20a1Yu8U-4" style="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;labelPlacement=auto;" target="_S8eMo8ylAHS20a1Yu8U-5">
            <mxGeometry relative="1" as="geometry">
              <Array as="points" />
            </mxGeometry>
          </mxCell>
        </UserObject>
        <mxCell id="jch8oofR5kdE_jP178nP-1" connectable="0" parent="_S8eMo8ylAHS20a1Yu8U-8" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;" value="push" vertex="1">
          <mxGeometry relative="1" x="0.0108" as="geometry">
            <mxPoint as="offset" />
          </mxGeometry>
        </mxCell>
        <UserObject label="" mermaidId="e:C-&gt;D#0" mermaidBaseStyle="curved=1;startArrow=none;endArrow=block;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1;exitY=0.51;entryX=0;entryY=0.51;" mermaidBaseValue="" id="jch8oofR5kdE_jP178nP-0">
          <mxCell edge="1" parent="MfG5D6IRNrwEE1fq7dbP-0" source="_S8eMo8ylAHS20a1Yu8U-4" style="curved=1;startArrow=classic;endArrow=none;endSize=7;strokeColor=light-dark(#333333,#cccccc);exitX=1.007;exitY=0.787;entryX=0.007;entryY=0.774;startFill=1;endFill=0;entryDx=0;entryDy=0;entryPerimeter=0;exitDx=0;exitDy=0;exitPerimeter=0;" target="_S8eMo8ylAHS20a1Yu8U-5">
            <mxGeometry relative="1" x="-0.497" as="geometry">
              <Array as="points" />
              <mxPoint x="646" y="65" as="sourcePoint" />
              <mxPoint x="696" y="65" as="targetPoint" />
            </mxGeometry>
          </mxCell>
        </UserObject>
        <mxCell id="jch8oofR5kdE_jP178nP-2" connectable="0" parent="jch8oofR5kdE_jP178nP-0" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;" value="clone/pull" vertex="1">
          <mxGeometry relative="1" x="-0.4069" y="-5" as="geometry">
            <mxPoint x="17" y="2" as="offset" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>

```

## Glossary

- **Repository (repo)** – the project folder plus its complete history of changes, stored in a hidden `.git` folder
- **Working directory / workspace** – the actual files you see and edit on your computer
- **Staging area** – where you collect the changes you want in your next commit (`git add`)
- **Commit** – a saved snapshot of staged changes, with a message, author and time (`git commit -m "message"`)
- **Branch** – an independent line of work; `main` is usually the main one
- **Checkout / switch** – move to another branch or version (`git switch <branch>`; the older command is `git checkout`)
- **Merge** – combine the changes from one branch into another
- **Clone** – copy a remote repository to your machine for the first time (`git clone <url>`)
- **Push** – upload your local commits to the remote repo (`git push`)
- **Pull** – download and merge new commits from the remote repo (`git pull`)
- **Remote** – a copy of the repo hosted elsewhere, usually named `origin`
- **VCS server / hosting service** – where remote repos live, e.g. GitHub, GitLab, Bitbucket
  - Note: **Git** is the tool; **GitHub** is a website that hosts Git repositories

## Everyday commands

| Command | What it does |
| --- | --- |
| `git init` | Start a new repo in the current folder |
| `git clone <url>` | Copy a remote repo to your machine |
| `git status` | Show what has changed and what is staged |
| `git add <file>` / `git add .` | Stage one file / all changes |
| `git commit -m "message"` | Save staged changes as a commit |
| `git log --oneline` | List past commits |
| `git switch -c <name>` | Create a new branch and move to it |
| `git push` / `git pull` | Send / fetch commits to / from the remote |
