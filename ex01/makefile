#--------------------------------------------------------------------------------#
#                                                                                #
#                .                                                               #
#              *###. +..                                                         #
#             .###%####*.-*...                                                   #
#             -##%%%%*%#*%#  :                                                   #
#             +#%%%=.*%%%%+%%....                                                #
#            .#%%%%%#**%*%=%%%%....                                              #
#            .###%%-%+*:%%%%%%%@  .*     .                                       #
#            .%%%%%%%*@%#...*: #.  .=. #      -                                  #
#       .    .#=%%%%%*%%@%*. =.     ..= @  +                                     #
#      .*%#.. +%%@%@@@#@@.=:# .  :  * .@                                         #
#       ..@#:.#%%%@@@@%@@:-:*.-.. ..  . :.                                       #
#           #%*%%%=%%* +%%@+....# % - *  +        .                              #
#            .#%#%:=%%=#*..+#: ....... :. ..                                     #
#            =..%%%##*%.::..+*...  ..   .  .                                     #
#               ..%%-@*-.:%@:.. .#.=.  . .. ..                                   #
#                 . @@@=%%@:+.-*--:.:.+....+  :                                  #
#       .        ... @%-%:#.%@..+..* %..=  ... .*@=:.                            #
#                #  ....#@@%#*:.**.@@**..%--.  ..@...               .#....       #
#              ....  . ...@@@.%.+%*=-#.:::+.  . .  %  +*..                       #
#                    .   ...@@-%@-.#-.@..#:.... .   *..             :            #
#                   =      ..#@#@@+:--@-@.::.%.  ...@ .. -                       #
#                  ..      .  .%@@@@=%@@ #:.--+. -   .    .@.-=.        ..      .#
#      ..       .    ...-+*#==--@@@@@:. @@:-%..#=.:.-..  .   :.        . :*%.    #
#                                ..%@@@@.@:%#=+*@%..    .**.-. @. * ..... =.*..  #
#                             .    . @@+.@.#@:+--..=.::.: :.:..--+=... ..........#
#                      . .... ..... ..:@@@@*@..@....-*+:.+#@:@@ .... ....... ....#
#              ....   ::::*++-:.=:    .::+@@@@%@%*.#-. -.@@  .  ....           ..#
# **-....  .  .=#:+-..        .. ..  .... .#@@@%+=@-#@.                      ....#
#.-.     ........=:..     .+.-#+*##+##++#%%%#@@@=-                               #
#  .    .... . . . ..   . . .*-...#+==:=..:@#.                                  .#
#   .#+.  . .++.     .:+:==:.. .:*##+=-@=..                                      #
#       . .-=:..:-. ....  ....=*=--@%@.                                          #
#    .  .   ...-%+=+%.#%%=::.=......                                             #
#+-----:::..     ..........-@:@                                                  #
#..        .. . .   ..+...%.                                                     #
#:         ....+#-..                                                             #
#... ......                                                                      #
#..                                                                              #
#.                                                                               #
#                         Bless the Maker and His water.                         #
#                       Bless the coming and going of Him.                       #
#                       May His passage cleanse the world.                       #
#                     May He keep the world for His people.                      #
#--------------------------------------------------------------------------------#

SRC = main.cpp Span.cpp
SRCDIR =

BIN = $(addprefix $(BINDIR),$(SRC:%.cpp=%.o))
BINDIR = bin/

INCDIR = inc/
INC = $(addprefix -I,$(INCDIR) .)

DEPDIR = dep/
DEPFLAGS = -MM -MF $@ -MT $@ -MT $(BINDIR)$(notdir $(basename $<)).o

CXX = c++
CXXFLAGS = -Wall -Wextra -Werror $(INC) -g -std=c++20

NAME = span
VPATH = $(SRCDIR)
.DEFAULT_GOAL = $(NAME)
.PHONY : all clean fclean re
.PRECIOUS : $(BINDIR) $(DEPDIR)

-include $(addprefix $(DEPDIR),$(SRC:%.cpp=%.d))

define libscmd
	for dir in $(dir $(LIB)); do \
		$(MAKE) -C $$dir $(1); done ;
endef

$(LIB) :
	+$(MAKE) -C $(dir $@)

# Default commands
all : $(NAME)
clean :
	$(RM) -r $(BINDIR)
	+$(call libscmd, clean)
fclean :
	$(RM) -r $(BINDIR) $(DEPDIR)
	$(RM) $(NAME)
	+$(call libscmd, fclean)
re :
	+$(MAKE) fclean
	+$(MAKE)

%/ :
	mkdir -p $@

$(DEPDIR)%.d : %.cpp | $(DEPDIR)
	$(CXX) $(CXXFLAGS) $(CPPFLAGS) $(DEPFLAGS) $<

$(BINDIR)%.o : %.cpp | $(BINDIR)
	$(CXX) $(CXXFLAGS) $(CPPFLAGS) -c -o $@ $<

# Extra commands
run : $(NAME); ./$(NAME)
debug : CXXFLAGS+=-g3
debug : re

# bread and butter
$(NAME) : $(BIN) $(LIB)
	$(CXX) $(CXXFLAGS) $(INC) -o $@ $^
