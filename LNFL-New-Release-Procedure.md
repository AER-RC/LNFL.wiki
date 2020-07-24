For the purposes of this documentation, the assumed LNFL release version is v3.3 (coming July 2020). The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/LNFL.git
git branch v3.3
git checkout v3.3
... (copy over modified files)
git commit -a -m 'code changes for LNFL v3.3'
git push origin v3.3
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/LNFL/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/LNFL.git
... (copy over modified files)
git commit -a -m 'code changes for LNFL v3.3'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/LNFL/releases). Tag and Release Title should be `v3.3`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/LNFL/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/LNFL/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/LNFL#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_lnfl` or model of interest

```
mkdir lnfl_v3.3
cd lnfl_v3.3
wget --output-document lnfl_v3.3.tar.gz https://github.com/AER-RC/LNFL/archive/v3.3.tar.gz
tar xvf lnfl_v3.3.tar.gz
mv LNFL-3.3/ lnfl
```

6. pull release into local version (automated every Sunday evening)

```
cd /nas/project/rc/rc1/lnfl_local_version
git pull
```

7. build local version (automated every Sunday evening)
