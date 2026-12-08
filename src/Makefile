# ADMB/muppet versions to bake into package
ADMB_VERSION=admb-13.2
MUPPET_VERSION=2a4ed80

# Work dirs to build sources
# Set to e.g. "/tmp/$(ADMB_VERSION)" to preserve sources between installs for development
ADMB_HOME=admb
MUPPET_HOME=Muppet_HCR

all: $(MUPPET_HOME)/Model/muppet

$(MUPPET_HOME)/Model/muppet: $(ADMB_HOME)/build/admb/admb
	[ -d "$(MUPPET_HOME)" ] || { mkdir -p "$(MUPPET_HOME)" && curl -sL "https://github.com/Hafro/Muppet_HCR/tarball/$(MUPPET_VERSION)" | tar -C "$(MUPPET_HOME)" --strip-components=1 -zxv; }
	$(ADMB_HOME)/build/admb/admb "$(MUPPET_HOME)/Model/muppet.tpl"

# Build ADMB's ~1500 objects in parallel: with as many jobs as there are CPUs, up to 8, unless
# make was already given a -j (e.g. MAKEFLAGS=-j4 in the environment), which then applies.
# - Checked in the recipe, since GNU make before 4.4 only shows -j in MAKEFLAGS to recipes.
#   (Before 4.2, MAKEFLAGS shows no trace of -j1, so that still gets 8 jobs.)
# - $(MAKE), not make, so that ADMB's build gets that -j.
$(ADMB_HOME)/build/admb/admb:
	[ -d "$(ADMB_HOME)" ] || { mkdir -p "$(ADMB_HOME)" && curl -sL "https://github.com/admb-project/admb/tarball/$(ADMB_VERSION)" | tar -C "$(ADMB_HOME)" --strip-components=1 -zxv; }
	case " $$MAKEFLAGS" in \
	    *" -j"* | *jobserver*) jobs= ;; \
	    *) jobs=-j$$(nproc 2>/dev/null || getconf _NPROCESSORS_ONLN 2>/dev/null || echo 1) ; \
	       [ "$${jobs#-j}" -gt 8 ] && jobs=-j8 ;; \
	esac ; \
	$(MAKE) -C "$(ADMB_HOME)" $$jobs
