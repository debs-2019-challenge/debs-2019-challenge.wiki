Our online evaluation system is up and running at https://se.inf.tu-dresden.de/debs2019/

In order to enter the contest officially by getting your system evaluated on our platform, you need to do the following two steps: 

1) Register at docker hub (free) and push your container to docker hub.

The image must be publicly available so that our system can pull the container without authentication. But you can/should choose a name for your id and image that does not disclose your identity to avoid having competitors potentially looking and analyzing your image.

2) Send us (andre.martin@tu-dresden.de) your team name that you would like to have appear on the leader board, and the URL to the previously pushed docker image.

## How does the evaluation system work?

The system will poll docker hub periodically (every 60s) and check if your image has been updated. If so, the newer version will be enqueued for evaluation, the benchmark executed and the ranking table updated.

The evaluation system is the same as the one that you are already using for local testing except that we will use a different data set for the final evaluation.

If you got any questions, please post them in the issue tracker: https://github.com/debs-2019-challenge/debs-2019-challenge/issues

For local evaluation/testing you can download a docker compose based setup at https://github.com/debs-2019-challenge/debs-2019-challenge. Questions regarding the data set and the evaluation platform should be posted in the issue tracker of the aforementioned git repository.
