FROM ghcr.io/telegramdesktop/tdesktop/centos_env:latest AS build

USER root

ARG APP_VERSION

WORKDIR /build

# centos_env:latest is built from tdesktop dev, so the cmake submodule (cmake_helpers) must
# match tdesktop dev, not AyuGram's older pin. cmake_helpers builds some ThirdParty libraries
# from its own source lists (hunspell, lz4, ...), so those submodules follow tdesktop too.
# The list is taken from what cmake references; lib_*, codegen and tgcalls stay AyuGram's.
RUN git clone --depth 1 --branch dev \
    https://github.com/AyuGram/AyuGramDesktop.git src \
 && cd src \
 && git submodule update --init --recursive --depth 1 \
 && git clone --depth 1 --filter=blob:none --no-checkout \
    https://github.com/telegramdesktop/tdesktop.git /tmp/tdesktop \
 && sync_with_tdesktop() { \
      local sha; \
      sha=$(git -C /tmp/tdesktop ls-tree HEAD "$1" | awk '$2 == "commit" {print $3}'); \
      if [ -z "$sha" ] || [ ! -e "$1/.git" ] || [ "$sha" = "$(git -C "$1" rev-parse HEAD)" ]; then return 0; fi; \
      echo "sync $1 -> $sha"; \
      git -C "$1" fetch --depth 1 origin "$sha" \
        && git -C "$1" checkout -q "$sha" \
        && git -C "$1" submodule update --init --recursive --depth 1; \
    } \
 && sync_with_tdesktop cmake \
 && for dir in Telegram/ThirdParty/*/; do \
      name=$(basename "$dir"); \
      if grep -rqE "(ThirdParty|third_party_loc\})/${name}\b" cmake; then \
        sync_with_tdesktop "Telegram/ThirdParty/${name}" || exit 1; \
      fi; \
    done \
 && rm -rf /tmp/tdesktop

RUN chown -R user:user /build

# The image points CARGO_HOME at /usr/src/tdesktop/.cargo (tdesktop mounts its sources there),
# which does not exist and is not writable by `user`: keep cargo's registry in the build dir
ENV CARGO_HOME=/build/.cargo

RUN su user -c ' \
      cd /build/src && \
      sed -i "s/if (NOT CMAKE_GENERATOR MATCHES \"Visual Studio|Xcode\")/if (FALSE)/" Telegram/cmake/generate_lang.cmake && \
      grep -q "if (FALSE)" Telegram/cmake/generate_lang.cmake && \
      cd /build/src/Telegram && \
      ./configure.sh \
        -D TDESKTOP_API_ID=2040 \
        -D TDESKTOP_API_HASH=b18441a1ff607e10a989891a5462e627 && \
      cd ../out && \
      cmake -D CMAKE_C_FLAGS="-Wno-error=stringop-overread" . && \
      cmake --build . --config Release -j$(nproc) \
    '

RUN test -f src/out/Release/AyuGram

FROM ubuntu:24.04 AS package

RUN apt-get update \
 && apt-get install --no-install-recommends -y dpkg-dev e2fsprogs \
 && rm -rf /var/lib/apt/lists/*

ARG DEBFULLNAME
ARG DEBEMAIL
ARG APP_VERSION

WORKDIR /build

COPY --from=build /build/src/out/Release/AyuGram usr/bin/aygram-desktop
COPY --from=build /build/src/.github/AyuGram.png \
    usr/share/icons/hicolor/512x512/apps/com.ayugram.desktop.png

RUN mkdir -p DEBIAN usr/share/applications usr/share/dbus-1/services

RUN printf 'Package: ayugram\n\
Version: %s\n\
Section: net\n\
Priority: optional\n\
Architecture: amd64\n\
Maintainer: %s <%s>\n\
Depends: libc6, ca-certificates\n\
Description: AyuGram Desktop\n\
 ToS breaking Telegram client with enhanced features.\n' \
    "${APP_VERSION}" "${DEBFULLNAME}" "${DEBEMAIL}" > DEBIAN/control

RUN printf '#!/bin/sh\n\
set -e\n\
chmod +x /usr/share/applications/com.ayugram.desktop\n\
chattr +i /usr/share/applications/com.ayugram.desktop\n\
exit 0\n' > DEBIAN/postinst && chmod 755 DEBIAN/postinst

RUN printf '#!/bin/sh\n\
set -e\n\
chattr -i /usr/share/applications/com.ayugram.desktop 2>/dev/null || true\n\
exit 0\n' > DEBIAN/prerm && chmod 755 DEBIAN/prerm

RUN printf '[Desktop Entry]\n\
Name=AyuGram Desktop\n\
Comment=Desktop version of AyuGram - ToS breaking Telegram client\n\
Comment[ru_RU]=Альтернативный мессенджер для Telegram\n\
Exec=env DESKTOPINTEGRATION=1 /usr/bin/aygram-desktop -- %%u\n\
Icon=com.ayugram.desktop\n\
Terminal=false\n\
StartupWMClass=AyuGram\n\
Type=Application\n\
Categories=Chat;Network;InstantMessaging;Qt;\n\
MimeType=x-scheme-handler/tg;x-scheme-handler/tonsite;\n\
Keywords=tg;chat;im;messaging;messenger;sms;telegram;tdesktop;\n\
Actions=quit;\n\
DBusActivatable=true\n\
SingleMainWindow=true\n\
X-GNOME-UsesNotifications=true\n\
X-GNOME-SingleWindow=true\n\
\n\
[Desktop Action quit]\n\
Exec=env DESKTOPINTEGRATION=1 /usr/bin/aygram-desktop -quit\n\
Name=Quit AyuGram\n\
Icon=application-exit\n' > usr/share/applications/com.ayugram.desktop

RUN printf '[D-BUS Service]\n\
Name=com.ayugram.desktop\n\
Exec=/usr/bin/aygram-desktop\n' > usr/share/dbus-1/services/com.ayugram.service

RUN mkdir -p /out && dpkg-deb --root-owner-group --build . /out/ayugram_${APP_VERSION}_amd64.deb

FROM scratch
COPY --from=package /out/*.deb /
