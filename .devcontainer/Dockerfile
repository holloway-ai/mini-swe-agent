FROM mcr.microsoft.com/vscode/devcontainers/miniconda:0-3
RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor > /usr/share/keyrings/yarn-archive-keyring.gpg \
    && chmod a+r /usr/share/keyrings/yarn-archive-keyring.gpg
RUN conda install -y -c conda-forge uv && conda clean -afy 