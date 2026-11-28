# Covalent meta-service image: stock apache/doris:ms-4.1.5 with doris_cloud rebuilt from this branch.
# Build doris_cloud first (see COVALENT.md), copy output/ms/lib/doris_cloud next to this Dockerfile, then:
#   docker build -t <registry>/doris:ms-4.1.5-batch250-recyclefix-fdbmut .
FROM apache/doris:ms-4.1.5
COPY doris_cloud /opt/apache-doris/ms/lib/doris_cloud
