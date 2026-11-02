# Run TransDecoder Using Docker

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/r/trinityrnaseq/transdecoder/), which contains TransDecoder and the software it uses: DIAMOND, BLAST+ and HMMER.

Pull the image for a specific release (recommended, so that results can be reproduced):

    % docker pull trinityrnaseq/transdecoder:7.0.0

or the latest release:

    % docker pull trinityrnaseq/transdecoder:latest

Run the TransDecoder wrapper, mounting your working directory into the container:

    % docker run --rm -v `pwd`:/data trinityrnaseq/transdecoder:7.0.0 \
          TransDecoder -t /data/target_transcripts.fasta -O /data/transdecoder_outdir

>Important: give input and output paths as seen inside the container (here under `/data`), and specify the output directory with `-O`.

>see [main documentation](https://github.com/TransDecoder/TransDecoder/wiki#running-transdecoder) for TransDecoder usage and options

The two phases and the other utilities are under `/usr/local/bin/util/` in the image, for example:

    % docker run --rm -v `pwd`:/data trinityrnaseq/transdecoder:7.0.0 \
          /usr/local/bin/util/TransDecoder.LongOrfs -t /data/target_transcripts.fasta -O /data/transdecoder_outdir


## Homology searches in the container

DIAMOND, BLAST+ and HMMER are installed in the container and are on the PATH, so the wrapper's homology options work directly:

    % docker run --rm -v `pwd`:/data trinityrnaseq/transdecoder:7.0.0 \
          TransDecoder -t /data/target_transcripts.fasta -O /data/transdecoder_outdir \
             --blast_search_pep /data/uniprot_sprot.fasta --pfam-search-db /data/Pfam-A.hmm

The tools can also be run on their own, for example:

    % docker run --rm -v `pwd`:/data trinityrnaseq/transdecoder:7.0.0 diamond ...parameters...


# Running TransDecoder Using Apptainer (Singularity)

If you prefer [Apptainer](https://apptainer.org/) (formerly Singularity), for example on a shared cluster without Docker, build an image from the Docker image:

    % apptainer build transdecoder.v7.0.0.sif docker://trinityrnaseq/transdecoder:7.0.0

and run it like so:

    % apptainer exec -e transdecoder.v7.0.0.sif \
          TransDecoder -t target_transcripts.fasta -O transdecoder_outdir

Apptainer mounts your home directory and the current directory by default, so paths can be given as on the host. Use `--bind /path/on/host` for data elsewhere. With Singularity, replace `apptainer` with `singularity` in the commands above.

>We no longer provide pre-built Singularity image files; build one from the Docker image as shown.
