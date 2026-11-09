This runbook describes the end-to-end release procedure for Apache Cloudberry (Incubating), from starting the release discussion to publishing the final release.

```mermaid
flowchart LR
    A([Start])
    A --> B[Release Discussion]
    B --> C[Prepare RC]
    C --> D[Upload to dist/dev]

    D --> E["Community Vote<br/> ① ≥72h<br/> ② ≥3 binding +1"]
    E --> F{Passed?}
    F -- No --> C

    F -- Yes --> G["Incubator Vote<br/> ① ≥72h<br/> ② ≥3 IPMC binding +1"]
    G --> H{Passed?}
    H -- No --> C

    H -- Yes --> I

    subgraph Post-release
        direction TB
        I[Publish Release<br/>Promote to dist/release]
        I --> J[Post-release Tasks<br/>Git Tag · Website · ANNOUNCE<br/>GitHub Release<br/>Generate binaries]
        J --> K([Done])
    end
```

> [!NOTE]
> Now the latest Incubator Cookbook explicitly allows a podling to run its PPMC release vote and Incubator PMC (IPMC) vote at the same time, at the podling’s discretion, rather than having to run them sequentially. The two vote threads should link to each other so that reviewers can follow both. See: https://lists.apache.org/thread/1hdsvbqdw1ft80j3jgl3tpzw5jyj8nqp

# Release Roles and Responsibilities

The Release Manager (RM) is responsible for coordinating the release process, including preparing release candidates, managing votes, publishing approved artifacts, and sending release announcements.

The RM does not decide whether a release is accepted. The release approval is determined through the Cloudberry community and Incubator PMC voting process.

Before starting the release, make sure you have:

- Apache account
- Committer access to required repositories
- GPG key published to Apache KEYS
- SVN access to dist.apache.org

# Prepare GPG Key (Required only if you do not already have an Apache-approved GPG key.)

Please refer to the [GPG Key Setup](https://github.com/apache/cloudberry/wiki/GPG-Key-Setup) page to create your GPG key and upload to the Apache infrastructure. Each Release Manager only needs to create a GPG key once, which can be reused for subsequent releases. If it is set up, you can see your own key here: https://downloads.apache.org/incubator/cloudberry/KEYS.

# Starting the Release Discussion

Start a discussion on the dev mailing list.

- To: `dev@cloudberry.apache.org`
- Subject:`[DISCUSS] Release Apache Cloudberry x.x.0`
- Body template:

```
Hello, Apache Cloudberry Community,

This is a call for a discussion to release Apache Cloudberry version x.x.0. I would like to take the Release manager role for this release.

Please leave your comments here about this release plan. We will bump the version in repo and start the release process after the discussion.

Thanks,

XXX
```

If there are no objections and the community agrees to proceed, the Release Manager can start preparing the release candidate.w

# Creating a Release Candidate

## Align the release branch commit and version info

- You must make sure all commits intended for this release have been cherry-picked to the release branch and passed all the CI tests (GitHub Actions, and required branch protections).
- You must make sure the version information are correct in the **release branch** (like `REL_2_STABLE`):
  - For the Cloudberry core: you need to update the version info in the `configure.ac` and `pom.xml` files, then regenerate the `configure` file using the command `autoconf` (currently Rocky Linux 9). 
    - You can take this commit as a reference: https://github.com/apache/cloudberry/pull/1564/changes
  - For the `cloudberry-backup`: you need to update the version info in the `VERSION` file. 
  - For the `cloudberry-pxf`：you need to update the version info in the `version` file. 
    - Example: https://github.com/apache/cloudberry-pxf/commit/59dcedd21e8867dcc133df6527b99b4fa4d7b977

## Creating a tag

If you want to ship the new release with other components, like `cloudberry-pxf`, `cloudberry-backup`, or `cloudberry-go-libs`, besides the cloudberry core, you need to create the RC tags for each of them.

Common rules for the tag:
- Release candidate tag: `x.x.0-incubating-rcN`
- Final release tag: `x.x.0-incubating`

We take the example of creating an RC1 tag for the cloudberry core.

```bash
# Clone the source using the SSH
git clone git@github.com:apache/cloudberry.git

# Check out the target release branch
cd cloudberry/
git checkout REL_2_STABLE

# Create the tag with the latest commit SHA
# You can use the latest commit SHA to replace 2ffcxxxxx
git tag -a x.x.0-incubating-rc1 2ffcxxxxx -m "Apache Cloudberry (Incubating) x.x.0-incubating-rc1 Release Candidate"

# verify the tag info
git log -n 1
git cat-file -p x.x.0-incubating-rc1
git describe

# Push to the upstream repo and then you can view the latest tag on GitHub
git push origin x.x.0-incubating-rc1
```

## Generate the artifacts

We have a release script for cloudberry core, `cloudberry-pxf`, `cloudberry-backup` and `cloudberry-go-libs`.

Before going ahead, you can copy the latest [`cloudberry-release.sh`](https://github.com/apache/cloudberry/blob/main/devops/release/cloudberry-release.sh), [`cloudberry-pxf-release.sh`](https://github.com/apache/cloudberry-pxf/blob/main/package/cloudberry-pxf-release.sh), [`cloudberry-backup-release.sh`](https://github.com/apache/cloudberry-backup/blob/main/cloudberry-backup-release.sh) and [`cloudberry-go-libs-release.sh`](https://github.com/apache/cloudberry-go-libs/blob/main/cloudberry-go-libs-release.sh) to a new work directory.

> [!NOTE]
> 1. Since we have created the `git tag` manually in the above steps, so we need to add the option `--force-tag-reuse` to the following command to reuse the existing tags.
> 2. Please make sure you have cloned the repos to your local work directories
> 3. The following operations all happens under the release branch (like `REL_2_STABLE`), not `main` branch; Please note `cloudberry-go-libs` has no release branch yet.

Then, you can run the release scripts to generate the artifacts:

- Cloudberry core:

```
# Make sure initialize submodules for cloudberry core
# Or else you will face an error when generating the artifact
git submodule update --init --recursive

./cloudberry-release.sh --stage \
  --tag x.x.0-incubating-rc1 \
  --force-tag-reuse \
  --repo ~/cloudberry \
  --gpg-user your@apache.org
```

Expected output files (**.tar.gz, .tar.gz.asc, and .tar.gz.sha512** will all be uploaded to the `dist/dev/incubator/cloudberry`.):
```
apache-cloudberry-x.x.0-incubating-src.tar.gz
apache-cloudberry-x.x.0-incubating-src.tar.gz.asc
apache-cloudberry-x.x.0-incubating-src.tar.gz.sha512
```

- cloudberry-pxf:

```
./cloudberry-pxf-release.sh --stage \
  --tag x.x.0-incubating-rc1 \
  --force-tag-reuse \
  --repo ~/cloudberry-pxf \
  --gpg-user your@apache.org
```

Expected output files:
```
apache-cloudberry-pxf-x.x.0-incubating-src.tar.gz
apache-cloudberry-pxf-x.x.0-incubating-src.tar.gz.asc
apache-cloudberry-pxf-x.x.0-incubating-src.tar.gz.sha512
```

- cloudberry-backup:

```
./cloudberry-backup-release.sh --stage \
  --tag 2.0.0-incubating-rc1 \
  --force-tag-reuse \
  --repo ~/cloudberry-backup \
  --gpg-user your@apache.org
```

Expected output files:
```
apache-cloudberry-backup-2.2.0-incubating-src.tar.gz
apache-cloudberry-backup-2.2.0-incubating-src.tar.gz.asc
apache-cloudberry-backup-2.2.0-incubating-src.tar.gz.sha512
```

For more details, you can read [Release Staging Guide](https://github.com/apache/cloudberry/wiki/Release-Staging-Guide).

## Verify the release artifacts locally

It's recommended you build the cloudberry core, cloudberry-backup and cloudberry-pxf on your local machine to verify:

- The source artifacts can be untar
- The components can be built successfully from source on different OSs (Rocky 8/9/10, Ubuntu 22.04/24.04, etc.)
- The GPG key is right: 
  - Verify individually: `gpg --verify apache-cloudberry-x.x.0-incubating-src.tar.gz.asc apache-cloudberry-x.x.0-incubating-src.tar.gz`
  - Verify all at once: `for i in *.tar.gz; do echo "Verifying $i"; gpg --verify $i.asc $i; done`
- The SHA512 is Ok: 
  - Verify individually: `sha512sum -c apache-cloudberry-x.x.0-incubating-src.tar.gz.sha512`
  - Verify all at once: `for i in *.tar.gz; do echo "Checking $i"; sha512sum -c $i.sha512; done`
- Run Apache RAT check to verify source license headers: `mvn apache-rat:check`
- (**Optional but recommended**) Run the `Release Check` with LLM skill: https://github.com/apache/incubator/tree/master/tools/skills/releasecheck

## Upload to the `dist/dev/incubator/cloudberry`

As we described in the [GPG Key setup](https://github.com/apache/cloudberry/wiki/GPG-Key-Setup#add-your-gpg-public-key-to-the-project-keys-file), there are two folders for our release. One is `dev` folder for the release candidates (`https://dist.apache.org/repos/dist/dev/incubator/cloudberry`), the other `release` folder is for the approved release (`https://dist.apache.org/repos/dist/release/incubator/cloudberry`).

You can create a new release candidate directory for the new release RC:

```
svn co https://dist.apache.org/repos/dist/dev/incubator/cloudberry cloudberry-dev
cd cloudberry-dev
mkdir -p x.x.0-incubating-rc1
```

Then copy or move all the artifacts and their signature and checksum files to the new directory, and upload to the Apache SVN site.

```
svn status # check the file status
svn add x.x.0-incubating-rc1/* # add the new files
svn status # check the latest status
svn commit -m "Adding Apache Cloudberry x.x.0-incubating-rc1" # Upload to the ASF SVN site
```

Once finishing the uploading, you can visit the URL to see all the artifacts and make sure all the artifacts are uploaded correctly: https://dist.apache.org/repos/dist/dev/incubator/cloudberry.

# First Phase Vote: Vote in the Cloudberry Community

1. Vote on Cloudberry Dev mailing list 

> **Example case**: https://lists.apache.org/thread/f1wyc9sjxg5rt4comdgfsfp2vtpm5mqf. 

- To: `dev@cloudberry.apache.org`
- Subject: `[VOTE] Release Apache Cloudberry (Incubating) x.x.0-rc1`
- Body template:

```
Hi all,

I would like to call a VOTE to release Apache Cloudberry (Incubating) x.x.0-rc1.

## Release Candidate Artifacts

This vote covers the source release artifacts for Apache Cloudberry (Incubating) x.x.0-rc1, including the core Cloudberry project and the components cloudberry-backup and cloudberry-pxf.

Staged release artifacts:
https://dist.apache.org/repos/dist/dev/incubator/cloudberry/x.x.0-incubating-rc1/

Git tag & commit for the release:
- cloudberry
 https://github.com/apache/cloudberry/tree/x.x.0-incubating-rc1
 https://github.com/apache/cloudberry/commit/bdf90c5xxxxxxx

- cloudberry-backup
 https://github.com/apache/cloudberry-backup/tree/x.x.0-incubating-rc1
 https://github.com/apache/cloudberry-backup/commit/c909fbexxxxxx

- cloudberry-pxf
 https://github.com/apache/cloudberry-pxf/tree/x.x.0-incubating-rc1
 https://github.com/apache/cloudberry-pxf/commit/59dceddxxxxxxxxxx

KEYS file:
https://downloads.apache.org/incubator/cloudberry/KEYS

GPG signature key: 9A36AA272348A20XXXXXXXXXX(/*Your own GPG key*/)

The GPG user ID(s): XXX XXXX <yourid@apache.org>

## How to Vote

Please review the release and cast your vote below. If you are a PPMC member, please indicate whether your vote is binding. Also, it is helpful to list the items you verified when casting your vote in your reply - it shows what you vote for.

[ ] +1 Approve the release
[ ]  0 No opinion
[ ] -1 Disapprove (please explain why)

The vote is open for at least 72 hours and will close no earlier than March X, 2026 at 08:00 UTC.

## Checklist for reference:

[ ] Download links are valid and accessible.
[ ] GPG signature is valid for the release artifact using the KEYS file.
[ ] SHA512 checksums are correct and verified.
[ ] Source release artifact filename includes "incubating".
[ ] LICENSE, NOTICE, and DISCLAIMER files exist and are accurate.
[ ] No unexpected binary files in the source release.
[ ] All source files have appropriate ASF headers (excluding generated files and legacy files).
[ ] Build completes successfully from source with clear instructions.

More detailed checklist, please refer to: 
https://github.com/apache/cloudberry/wiki/Source-Release-Checklist

Build/Install guides (for reference):
- cloudberry: https://cloudberry.apache.org/docs/deployment/quick-build#for-apache-cloudberry-XXX
- cloudberry-pxf: https://github.com/apache/cloudberry-pxf/blob/x.x.0-incubating-rc1/README.md
- cloudberry-backup: https://github.com/apache/cloudberry-backup/blob/x.x.0-incubating-rc1/README.md

## GPG Signature and SHA512 checksums Verification Instructions

Please refer to our step-by-step guide: 
https://cloudberry.apache.org/releases/#verifying-releases

## About Convenience Binaries

After this source release vote passes and the release is published, we plan to provide optional convenience binaries via GitHub Releases for easier testing. These binaries are not part of this vote and are not ASF release artifacts.

Thanks for reviewing and voting!

Best,
XXXX
```

2. Close the vote with the result:

> **Example case**: https://lists.apache.org/thread/yds1mkcn3v0c4xmdzh897xwnpdobgcnf

- To: `dev@cloudberry.apache.org`
- Subject: `[RESULT] [VOTE] Release Apache Cloudberry (Incubating) x.x.0-rc1`
- Body template:

```
Hi all,

The vote to release Apache Cloudberry (Incubating) x.x.0-rc1 has now closed.

The result is PASSED with the following votes:

+1 (binding) – N
- XXXXX
- XXXXX
- XXXXX

0 votes – 0
-1 votes – 0

With /*N*/ binding +1 votes and no objections, the PPMC has approved the release of Apache Cloudberry (Incubating) x.x.0-rc1.

The next step is to bring this release candidate to the Apache Incubator community for a vote on the general@incubator.apache.org mailing list for IPMC approval.

Thanks to everyone who reviewed and voted!

Best,
XXXX
```

# Second Phase Vote: Vote in the Apache Incubator Community

1. Vote on Apache Incubator community mailing list

> **Example case**: https://lists.apache.org/thread/pxcqfrbl8bdp256yxtxx5zr60y79nrkn

- To: `general@incubator.apache.org`
- Subject: `[VOTE] Release Apache Cloudberry (Incubating) x.x.0-rc1`
- Body template:

```
Hello Incubator Community,

This is a call for a vote to release Apache Cloudberry (Incubating) x.x.0-rc1.

The Apache Cloudberry (Incubating) community has voted to release version x.x.0-rc1. We now kindly request the Incubator PMC's approval.

Community vote thread:
https://lists.apache.org/thread/xxxxxxx

Vote result thread:
https://lists.apache.org/thread/xxxxxxx

Release candidate artifacts:
https://dist.apache.org/repos/dist/dev/incubator/cloudberry/x.x.0-incubating-rc1/

Git tag & commit for the release:
- https://github.com/apache/cloudberry/tree/x.x.0-incubating-rc1 (bdf90c5xxx)
- https://github.com/apache/cloudberry-backup/tree/x.x.0-incubating-rc1 (c909fbexxx)
- https://github.com/apache/cloudberry-pxf/tree/x.x.0-incubating-rc1 (59dceddxxx)

The artifacts have been signed with key [9A36AA272348A207E19xxxxxxxxx], corresponding to xxxx@apache.org, available here: https://downloads.apache.org/incubator/cloudberry/KEYS

Please vote on releasing this candidate as Apache Cloudberry (Incubating) x.x.0.

[ ] +1 Approve the release
[ ] 0 No opinion
[ ] -1 Disapprove (please explain why)

This vote will be open for at least 72 hours.

Checklist for reference:

[ ] Download links are valid and accessible.
[ ] GPG signature is valid for the release artifact using the KEYS file.
[ ] SHA512 checksums are correct and verified.
[ ] Source release artifact filename includes "incubating".
[ ] LICENSE, NOTICE, and DISCLAIMER files exist and are accurate.
[ ] No unexpected binary files in the source release.
[ ] All source files have appropriate ASF headers (excluding generated
files and legacy files).
[ ] Build completes successfully from source with clear instructions.

More detailed checklist, please refer to:
https://github.com/apache/cloudberry/wiki/Source-Release-Checklist

Build/Install guides (for reference):
- cloudberry: https://cloudberry.apache.org/docs/deployment/quick-build#for-apache-cloudberry-XX0
- cloudberry-pxf: https://github.com/apache/cloudberry-pxf/blob/x.x.0-incubating-rc1/README.md
- cloudberry-backup: https://github.com/apache/cloudberry-backup/blob/x.x.0-incubating-rc1/README.md

To learn more about Apache Cloudberry (incubating) , please see https://cloudberry.apache.org/


Best,
XXXX
On behalf of Apache Cloudberry (Incubating) community
```

2. Close the vote with the result

> Example case: https://lists.apache.org/thread/j9yoh66yx9j1ccdgqpys7blhoyqzshh7

- `general@incubator.apache.org`
- Subject: `[RESULT] [VOTE] Release Apache Cloudberry (Incubating) x.x.0-rc1`
- Body template:

```
Hello Incubator Community,

The vote to release Apache Cloudberry (Incubating) x.x.0-rc1 has passed with XXX +1 binding votes, XXX +1 non-binding, no +0 or -1 votes.

+1 binding:
- XXXX (binding)
- XXXX (binding)
- XXXX (binding)

+1 Non-binding:
- XXXX (non-binding)
- XXXX (non-binding)

Vote thread:
https://lists.apache.org/thread/xxxxxx

Thanks for reviewing and voting for our release candidate.

We will proceed with publishing the approved artifacts and sending out the
announcement soon.
```

# Publish the approved release

Maybe we have a few candidates for a release, only the final release candidate that has been approved by the Incubator PMC should be promoted to the official release.

```
svn mv https://dist.apache.org/repos/dist/dev/incubator/cloudberry/x.x.0-incubating-rc1 https://dist.apache.org/repos/dist/release/incubator/cloudberry/x.x.0-incubating -m "Promote Apache Cloudberry (Incubating) x.x.0-rc1 to x.x.0 after IPMC vote passed"
```

Once finishing the operation, you can visit the URL to see if the operation is successful: https://dist.apache.org/repos/dist/release/incubator/cloudberry/.

# Announce the new Release

## Add the final tags to the release branch

Just as we did in the step [Creating a tag](#creating-a-tag), we need to create the final release tag for the commits in each repos' release branch:

```
git tag -a x.x.0-incubating 2ffcxxxxx -m "Apache Cloudberry (Incubating) x.x.0-incubating Final Release"
```

## Generate the changelog

You can refer to [Release Changelog](https://github.com/apache/cloudberry/wiki/Release-Changelog) to generate a changelog between two versions. Then upload to the site: https://github.com/apache/cloudberry-site/tree/main/src/pages/releases.

## Update the website

We need to update the release page on the website: https://github.com/apache/cloudberry-site/blob/main/src/pages/releases/index.md.

## Announce the new Release

- From:  `YourApacheID@apache.org` (_Ensure that the email is sent from an `@apache.org` address, as required._)
- to:	`announce@apache.org`
- cc:	`general@incubator.apache.org`, `dev@cloudberry.apache.org`
- subject: `[ANNOUNCE] Apache Cloudberry (Incubating) x.x.0 released`
- body template:

```
The Apache Cloudberry (Incubating) community is pleased to announce the release of Apache Cloudberry (Incubating) version x.x.0.

Apache Cloudberry (Incubating) is a Massively Parallel Processing (MPP)
database for large-scale data analytics, derived from PostgreSQL and the
last open-source version of Greenplum Database. It is designed to support
both on-premise and cloud deployments, providing a scalable foundation
for data warehousing and advanced analytics.

This release covers the main Cloudberry project and the
two components cloudberry-backup and cloudberry-pxf.

Download and verification:
https://cloudberry.apache.org/releases

Changelog:
https://cloudberry.apache.org/releases/x.x.0-incubating

For documentation, visit:
https://cloudberry.apache.org/docs/

Website: https://cloudberry.apache.org

Resources:
- Repository: https://github.com/apache/cloudberry
- Discussions: https://github.com/apache/cloudberry/discussions
- Issue tracker: https://github.com/apache/cloudberry/issues
- Mailing list: https://lists.apache.org/list.html?dev@cloudberry.apache.org

Thanks to everyone who participated in the development and release!

Apache Cloudberry is an effort undergoing incubation at the Apache
Software Foundation (ASF), sponsored by the Apache Incubator PMC.
Incubation is required of all newly accepted projects until a review by
the Incubator PMC demonstrates that the project has met the ASF’s
requirements for community and process. While incubation status is not
necessarily a reflection of the project’s stability or readiness for
production, it does indicate that the project is working towards
compliance with ASF processes and governance.


XXX XX
On behalf of Apache Cloudberry (Incubating) Team
```

## Create a GitHub Release

1. Click [here](https://github.com/apache/cloudberry/releases/new) to create a new release.
2. Pick the git tag of this release version from the dropdown menu.
3. Make sure the branch target is the release branch `REL_2_STABLE`.
4. Copy the following template to the body:

```
> [!NOTE]
> Apache Cloudberry is an effort undergoing incubation at The Apache
Software Foundation (ASF), sponsored by the Apache
Incubator. Incubation is required of all newly accepted projects until
a further review indicates that the infrastructure, communications,
and decision making process have stabilized in a manner consistent
with other successful ASF projects. While incubation status is not
necessarily a reflection of the completeness or stability of the code,
it does indicate that the project has yet to be fully endorsed by the
ASF.

## Download

- Official Download: https://cloudberry.apache.org/releases#releases
- Changelog: https://cloudberry.apache.org/releases/x.x.0-incubating/#apache-cloudberry-xxx

## Convenience binaries

Convenience binaries are now available in the **Assets** section of this page. After downloading, please verify the signatures and checksums of the downloaded files as described in [Official Download](https://cloudberry.apache.org/releases). If you encounter any installation issues or have questions, feel free to reach out to us at [dev@cloudberry.apache.org](mailto:dev@cloudberry.apache.org).

## Contributors Team

> @xxx, @xxx, @xxxx

**Full Changelog**: https://github.com/apache/cloudberry/compare/x.x.0-incubating...x.x.0-incubating
```

5. Publish the release.

# Follow-ups

## Remove the old release

Once we have a new version final release, then we can remove the old releases. We only need the latest release in the `/dist/release/incubator/cloudberry`, and older releases will be available through the Apache archive.

For example, we have the 2.1.0 as the latest release, then we can remove the 2.0.0:

```bash
svn del -m "Archiving release 2.0.0" https://dist.apache.org/repos/dist/release/incubator/cloudberry/2.0.0-incubating/
```

## Remove the old RCs (Optional)

After a successful release, we also should remove obsolete release candidate (RC) artifacts from the `dist/dev/incubator/cloudberry`.

Other RCs created during the voting process (for example, `rc1`, `rc2`, etc.) are no longer needed after the final release is published and should be removed to keep the release staging area clean.

Before removing old RCs, make sure:

- The final release has been successfully published to `dist/release`.
- No ongoing vote is using the RC artifacts.
- The RC directories to be removed are obsolete.

For example, if `x.x.0-incubating-rc2` was the approved release candidate and has already been promoted, we can remove the previous RC:

```bash
svn del -m "Removing outdated release x.x.0 rc1" https://dist.apache.org/repos/dist/dev/incubator/cloudberry/x.x.0-incubating-rc1/
```

## Publish an announcement blog post

You can take the following blog posts as the reference to write your own announcement blog post:

- [Apache Cloudberry (Incubating) 2.1.0 Released](https://cloudberry.apache.org/blog/announce-apache-cloudberry-2.1.0)
- [Apache Cloudberry (Incubating) 2.0.0 Released](https://cloudberry.apache.org/blog/announce-apache-cloudberry-2.0.0)

## Generate convenience binaries

> [!Note]
> There are no strict rules requiring you to create convenience binaries alongside the official release for Apache. For the Apache release, this only means providing the source tarball and not including these convenience binaries in it. However, it would be preferable to provide these convenience binaries one week after the official release, as these convenience binary workflows can significantly reduce the amount of time required to create packages to a few hours.

You can follow the [Convenience Binaries (Workflow)](https://github.com/apache/cloudberry/wiki/Convenience-Binaries-(Workflow)) page to generate the convenience binaries for the Cloudberry core, `cloudberry-backup` and `cloudberry-pxf`.
