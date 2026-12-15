# Suwayomi preview v2.4.2512 runtime, this branch's jar (PR #2580, Comix) and
# Uchiyomi's dex2jar fix. The workflow puts the jar in the context as engine.jar
ARG SUWAYOMI_IMAGE=ghcr.io/suwayomi/suwayomi-server:v2.4.2512@sha256:27dd1b51c0497b8ed4ed7c22f8564483990ce04b376cacb73eab419e80022b75

FROM --platform=$BUILDPLATFORM eclipse-temurin:25-jdk AS build
WORKDIR /w
COPY engine.jar guard.sha256 Repack.java ./
COPY dex2jar dex2jar
# Stops the build if the jar has other dex2jar classes than the patch replaces.
RUN mkdir orig && cd orig && jar xf ../engine.jar com/googlecode/d2j/dex/Dex2jar.class com/googlecode/dex2jar/ir/ts/NewTransformer.class \
 && sha256sum -c ../guard.sha256
RUN mkdir out && javac -nowarn --release 11 -cp engine.jar -d out $(find dex2jar -name '*.java') \
 && java Repack.java engine.jar out tachidesk_latest.jar

FROM ${SUWAYOMI_IMAGE}
COPY --from=build /w/tachidesk_latest.jar /home/suwayomi/startup/tachidesk_latest.jar
