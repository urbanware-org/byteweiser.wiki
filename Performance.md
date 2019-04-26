**Table of contents**
*   [First steps](#first-steps)
*   [Testing environment](#testing-environment)
*   [File synchronization on the local system](#file-synchronization-on-the-local-system)
*   [File synchronization from the local to a remote system](#file-synchronization-from-the-local-to-a-remote-system)

----

## First steps

I have tested the performance of *ByteWeiser* and compared it with the results of *rsync*.

For that, I created a file (`file1`) consisting of random bytes (using `/dev/urandom`) with the size of 1 GigaByte and duplicated it. Then, I edited the duplicate (`file2`) using *Vim* (yes, seriously) and changed a single byte somewhere near the end of the file.

After that, I did the same with a 10 GigaByte file.

[Top](#)

## Testing environment

The tests shown below have been performed on my desktop system at work in April 2017.

Hardware:

*   **CPU:** *Intel Core i7-4770* @ 3.40GHz
*   **RAM:** 32 GigaByte DDR3
*   **Harddisk:** *Seagate Barracuda ST2000DM001*
    *   **Speed:** SATA 3Gb/s
    *   **Sectors:** 4K
    *   **File system:** *ext4*

Software:

*   **Operating system:** *Linux* (64-Bit)
*   **Tools used:**
    *   *rsync* 3.0.6
    *   *ByteWeiser* 1.0.1

[Top](#)

## File synchronization on the local system

Notice that the performance depends on the environment and the elapsed times are average values, no liability assumed.

### 1 GigaByte

 Tool | Command | Elapsed time |
------------ | ------------- | ---: |
 *rsync* | `rsync -avv file1 file2` | 00:11 min
 *rsync* | `rsync -avv --no-whole-file file1 file2` | 00:10 min
 *ByteWeiser* | `byteweiser.py -i file1 -o file2` | 00:03 min
 *ByteWeiser* | `byteweiser.py -i file1 -o file2 -q` | 00:02 min

### 10 GigaByte

 Tool | Command | Elapsed time |
------------ | ------------- | ---: |
 *rsync* | `rsync -avv file1 file2` | 03:12 min
 *rsync* | `rsync -avv --no-whole-file file1 file2` | 03:52 min
 *ByteWeiser* | `byteweiser.py -i file1 -o file2` | 02:42 min
 *ByteWeiser* | `byteweiser.py -i file1 -o file2 -q` | 02:31 min

[Top](#)

## File synchronization from the local to a remote system

Due to the fact, that *ByteWeiser* only supports local paths for the input and output files, the remote directory must be mounted locally (for example by using *CIFS* or *sshfs*).

For this test, the target file is located on a network-attached storage system, mounted to `/mnt/foo` using *CIFS*.

Notice that the performance depends on the environment and the elapsed times are average values, no liability assumed.

### 1 GigaByte

 Tool | Command | Elapsed time |
------------ | ------------- | ---: |
 *rsync* | `rsync -avv file1 /mnt/foo/file2` | 00:09 min
 *rsync* | `rsync -avv --no-whole-file file1 /mnt/foo/file2` | 00:21 min
 *ByteWeiser* | `byteweiser.py -i file1 -o /mnt/foo/file2` | 00:09 min
 *ByteWeiser* | `byteweiser.py -i file1 -o /mnt/foo/file2 -q` | 00:08 min

### 10 GigaByte

 Tool | Command | Elapsed time |
------------ | ------------- | ---: |
 *rsync* | `rsync -avv file1 /mnt/foo/file2` | 01:38 min
 *rsync* | `rsync -avv --no-whole-file file1 /mnt/foo/file2` | 04:12 min
 *ByteWeiser* | `byteweiser.py -i file1 -o /mnt/foo/file2` | 01:34 min
 *ByteWeiser* | `byteweiser.py -i file1 -o /mnt/foo/file2 -q` | 01:32 min

[Top](#)
