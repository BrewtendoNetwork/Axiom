BREWURL ?= brewtendo.org
export BREWURL

PATCHES := act friends http miiverse ssl socket
STAGE   := build/stage

.PHONY: all clean stage $(PATCHES)

all: $(PATCHES)

stage:
	@rm -rf $(STAGE) && mkdir -p $(STAGE)
	@cp -r $(PATCHES) utils $(STAGE)/
	@find $(STAGE) -name '*.s' -exec sed -i 's/@BREWURL@/$(BREWURL)/g' {} +

$(PATCHES): stage
	@if [ -f $(STAGE)/$@/code.bin ]; then \
		$(MAKE) -C $(STAGE)/$@ && mkdir -p $@/out && cp $(STAGE)/$@/out/code.ips $@/out/; \
	else \
		echo "Skipping $@ patch: $@/code.bin missing"; \
	fi

clean:
	@rm -rf build
	@for d in $(PATCHES); do rm -rf $$d/out; done
