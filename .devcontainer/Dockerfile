FROM docker.uib.gmbh/opsi/opsidoc-antora:bookworm AS opsidoc-dev-container

LABEL maintainer Fabian Kalweit <f.kalweit@uib.de>



ARG USER_UID=1000
ARG USER_GID=$USER_UID
ARG USERNAME=opsidoc

ENV LC_ALL=C

RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
	&& apt-get update \
	&& apt-get install -y nodejs \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/*

RUN curl -LsSf https://astral.sh/uv/install.sh | sh

ENV UV_TOOL_DIR=/usr/local/share/uv/tools \
	UV_TOOL_BIN_DIR=/usr/local/bin \
	UV_PYTHON_INSTALL_DIR=/usr/local/share/uv/python

RUN /root/.local/bin/uv tool install --python 3.14 --extra-index-url https://pypi.uib.gmbh/simple opsi-dev-tools

COPY files /

RUN groupadd --gid $USER_GID $USERNAME \
	&& useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
	&& apt-get update \
	&& apt-get install -y sudo \
	&& echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
	&& chmod 0440 /etc/sudoers.d/$USERNAME \
	&& usermod --shell /bin/bash $USERNAME \
	&& chown -R $USERNAME:$USERNAME /home/$USERNAME


# WORKDIR /home

USER $USERNAME
