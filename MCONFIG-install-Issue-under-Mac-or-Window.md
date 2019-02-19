
### item 1: compiling Error of hconf.gperf as Below
	libs/parser/hconf.gperf:151:1 error: conflicting types for 'kconf_id_lookup'
	libs/parser/hconf.gperf:12:31: note: previous declaration of 'kconf_id_lookup' was here
	  static const struct kconf_id *kconf_id_lookup(register const char *str, register GPERF_LEN_TYPE len);


  Fixed: please modify the line 12 of file libs/parser/hconf.gperf

>
	static const struct kconf_id *kconf_id_lookup(register const char *str, register GPERF_LEN_TYPE len);
	to
	static const struct kconf_id *kconf_id_lookup(register const char *str, register size_t len);
>

### item 2: compiling Error of hconf.gperf as Below
	libs/parser/hconf.gperf:14: warni ng: junk after %% is ignored
	, defaulting to ANSI-Cption ANSI-C
	libs/parser/hconf.gperf:5: junk after declaration
	Makefile:2036: recipe for target 'libs/parser/hconf.c' failed
	make: *** [libs/parser/hconf.c] Error 1

  Fixed: please run below command

	sudo apt install dos2unix
	dos2unix libs/parser/hconfig.gperf
	make
