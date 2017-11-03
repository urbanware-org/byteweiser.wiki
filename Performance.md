I have tested the performance of *ByteWeiser* and compared it with the results of *rsync*.

For that, I created a file (`file1`) and duplicated it. Then, I edited the duplicate (`file2`) using *Vim* (yes, seriously) and changed a single byte at the end of the file.

Notice that the elapsed times are average values, no liability assumed.

## Local system

### Environment

The tests have been performed on my current system at work:

* **CPU:** *Intel Core i7-4770* @ 3.40GHz
* **RAM:** 32 GigaByte DDR3
* **Harddisk:** *Seagate Barracuda ST2000DM001*
  * **Speed:** SATA 3Gb/s
  * **Sectors:** 4K
  * **File system:** *ext4*
* **Operating system:** *Linux* (64-Bit)

### 1 GigaByte

Tool | Version | Command | Elapsed time | Verbose |
------------ | ------------- | ------------ | ------------ | ------------
*rsync* | 3.0.6 | `rsync -avv file1 file2` | 00:11 min | Yes
*rsync* | 3.0.6 | `rsync -avv --no-whole-file file1 file2` | 00:10 min | Yes
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o file2` | 00:03 min | Yes
*rsync* | 3.0.6 | `rsync -a file1 file2` | 00:09 min | No
*rsync* | 3.0.6 | `rsync -a --no-whole-file file1 file2` | 00:10 min | No
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o file2` -q | 00:02 min | No

### 10 GigaByte

Tool | Version | Command | Elapsed time | Verbose |
------------ | ------------- | ------------ | ------------ | ------------
*rsync* | 3.0.6 | `rsync -avv file1 file2` | 03:12 min | Yes
*rsync* | 3.0.6 | `rsync -avv --no-whole-file file1 file2` | 03:52 min | Yes
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o file2` | 02:42 min | Yes
*rsync* | 3.0.6 | `rsync -a file1 file2` | 03:01 min | No
*rsync* | 3.0.6 | `rsync -a --no-whole-file file1 file2` | 03:54 min | No
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o file2 -q` | 02:31 min | No

## Remote system

Due to the fact, that *ByteWeiser* only supports local paths for the input and output files, the remote directory must be mounted locally (for example by using *CIFS* or *sshfs*).

For this test, the target file is located on a *CIFS* mount in `/mnt/foo`.

### 1 GigaByte

Tool | Version | Command | Elapsed time | Verbose |
------------ | ------------- | ------------ | ------------ | ------------
*rsync* | 3.0.6 | `rsync -avv file1 /mnt/foo/file2` | 00:09 min | Yes
*rsync* | 3.0.6 | `rsync -avv --no-whole-file file1 /mnt/foo/file2` | 00:21 min | Yes
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o /mnt/foo/file2` | 00:09 min | Yes

### 10 GigaByte

Tool | Version | Command | Elapsed time | Verbose |
------------ | ------------- | ------------ | ------------ | ------------
*rsync* | 3.0.6 | `rsync -avv file1 /mnt/foo/file2` | 01:38 min | Yes
*rsync* | 3.0.6 | `rsync -avv --no-whole-file file1 /mnt/foo/file2` | 04:12 min | Yes
*ByteWeiser* | 1.0.0 | `byteweiser.py -i file1 -o /mnt/foo/file2` | 01:34 min | Yes
