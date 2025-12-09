# change MAININPUT,crashable_set and crashables
#Sample information from GM E2 2023 vcaa


# ACTIVITY INFO
#enter information of activities
# activity_ID, duration, predecessors(seperated by commas)
MAININPUT="""
a,6
b,4
c,7,a
d,5,b
e,10,b
f,4,c
g,3,d
h,7,d
i,6,c,g
j,6,e,h
k,4,f,i
l,1,j,k
"""

# WHAT UNIQUE ACTIVITES ARE CRASHABLE?
#Seperate by commas
#may be blank
crashable_set="a,b,f,h,i,k"


# CRASHABLE ACTIVITIES DETAILS
# more important than crashable_set
# what activities are crashable?
# acitivty name, amount crashable, cost per crash
# Seperate by commas
# id,amt_crashable,cost_per_crash
crashables="""
a,2,1500
b,2,2000
f,2,2500
h,2,1000
i,2,1500
k,2,3000
"""
# experimental support for wild card * (all activities)
# * overrides all other crashables
# eg *,2,100 everything is crashable twice at cost 100



# HOW MUCH CURRENCY CAN YOU SPEND ON CRASHING
# if no budget, set as large number eg 9e9 or 99999999 etc
budget=15000


# TOTAL UNITS OF TIME CRASHABLE
# set a limit for total amount of units of time 
# that you are allowed to crash accross all activities
total_unit_times_crashable=9e9
# note, is sum of units of time crashed per activity, not time reduction of overall duration


# TOTAL NUMBER OF UNIQUE CRASHED ACTIVITIES
# set a limit for total number of unique acitivities that may be crashed
total_unique_activities_crashable=9e9


#END OF INPUT
#Crtl+R to run (TI CAS)
##################################





inf=9e9

# code starts here
####################################
activity_list=[]

#####################
crashable_set=crashable_set.split(",")

debug=False
###################

def get_activities():
    global MAININPUT
    activities={}
    # instr=input("activity: ").lstrip()
    if MAININPUT not in ["",None]:
        instr=MAININPUT
    else:
        instr=input("Instr: ")

    all_l=instr.split("\n")
    
    #######################################
    cleanse(all_l)
    print(all_l)

    for a_str in all_l:
        
        a_l=a_str.lstrip().split(",")
        ########################################
        activity=a_l[0].lstrip()
        if "." not in a_l[1]:
            dur=int(a_l[1])
        else:
            dur=float(a_l[1])

        if len(a_l)>2:
            predecessors=[nodename.lstrip() for nodename in a_l[2:]]
        else:
            predecessors=[]
        
        activities[activity]={"duration":dur,"predecessors":predecessors}
    print()
    for act in activities:
        activities[act]["successors"]=[]

    for act in activities:
        if activities[act]["predecessors"]:
            for prev_act in activities[act]["predecessors"]:
                activities[prev_act]["successors"].append(act)

    global activity_list
    activity_list=[act for act in activities.keys()]

    
    starter_acts=[]
    ending_acts=[]
    for act in activities:
        # if no predecessors, add to starting acts
        if len(activities[act]["predecessors"]) ==0:
            activities[act]["predecessors"]=["START"]
            starter_acts.append(act)

        # if no sucessors, add to ending act
        if len(activities[act]["successors"]) ==0:
            ending_acts.append(act)
            activities[act]["successors"]=["END"]
    
    nstart={'duration':0,"successors":starter_acts,"predecessors":[]}
    nend={'duration':0,"predecessors":ending_acts,"successors":[]}
    activities["START"]=nstart
    activities["END"]=nend

    

    return activities



def cleanse(l:list):
    for i in range(len(l)):
        if l[i].lstrip("\n ")=="":
            l.pop(i)
            cleanse(l)
            return

def pprint_act(list):
    for i in list[0:2]:
        print(i,"  ",end="")
    if len(list)>2:
        for item in list[2:-1]:
            print(item,",",sep="",end="")
        print(list[-1],end="")
    print()

def first_dfs(activities,current,path,lengh,all_paths):
    global LPATH
    path=path.copy()
    path.append(current)

    activities[current]["fw_p_len"].append(lengh)

    newlengh=lengh+activities[current]["duration"]
    if current=="END":
        all_paths.append([path,lengh])
        return path,lengh
    
    bpath=[]
    blengh=0
    
    # print(current,activities[current]["successors"])

    for successor in activities[current]["successors"]:
        if successor in path:
            raise Exception("CYclic")
        f_path,f_lengh=first_dfs(activities,successor,path,newlengh,all_paths)
        
        if f_lengh>blengh:
            blengh=f_lengh
            bpath=f_path
    return bpath,blengh

def second_dfs(activities,current,lengh):
    bkplen=lengh-activities[current]["duration"]
    activities[current]["bk_p_len"].append(bkplen)
    # print(current)
    # print(activities[current])
    # print(activities["END"])
    if len(activities[current]["bk_p_len"])>=len(activities[current]["successors"]):
        lst=min(activities[current]["bk_p_len"])
        activities[current]["LST"]=lst

        for predecessor in activities[current]["predecessors"]:
            second_dfs(activities,predecessor,lst)


def dfs_start(activities):
    for act in activities:
        for item in ["fw_p_len","bk_p_len"]:
            activities[act][item]=[]
    all_paths=[]
    bp,bl= first_dfs(activities,"START",[],0,all_paths)

    second_dfs(activities,"END",bl)
    
    keylist=[act for act in activities]
    keylist.remove("START")
    keylist.remove("END")
    keylist.sort()
    keylist.insert(0,"START")
    keylist.append("END")
    print(keylist)
    print()
    print("[EST,LST] → SLACK")
    for act in keylist:
        est=max(activities[act]["fw_p_len"])
        activities[act]["EST"]=est
        lst=activities[act]["LST"]
        slack=lst-est
        activities[act]["slack"]=slack

        # print(f"{act} : [{est}, {lst}] -> {slack} ")
        if act not in ["START","END"]:
            print(act," : [",est,", ",lst,"] → ",slack,sep="")

        del activities[act]["bk_p_len"]
        del activities[act]["fw_p_len"]

  


    print("\nSorted All paths:")
    print("(Path_lengh, path)")
    sorted_paths=sorted(all_paths,key=lambda d: d[1],reverse=True)
    global crashable_set
    for ppair in sorted_paths:
        path,lengh=ppair
        path=path.copy()
        for i in range(len(path)):
            act=path[i]
            if act in crashable_set:
                # mark crashable
                path[i]="["+act+"]"
            else:
                path[i]=" "+act+" "

        pathstr=" | ".join(path)
        print(lengh," ",pathstr)
    print("Reminder, dummies may exist\n")


    print("Duration: ",bl)
    print("Critical Paths:")
    for ppair in sorted_paths:
        ppath,plengh=ppair
        if plengh==bl:
            print("\t",end="")
            pprint_list(ppath)

    return bp,bl,sorted_paths

##################################################
def union(l1,l2):
    ul=[]
    for i in l1:
        if i in l2:
            ul.append(i)
    return list(set(ul))

def crash_a_route(sorted_paths,crashed):
    sorted_paths=[l.copy() for l in sorted_paths]
    for i in range(len(sorted_paths)):
        if crashed in sorted_paths[i][0]:
            sorted_paths[i][1]-=1
    return sorted_paths

combinations=[]
def path_traveled__check(crashed):
    crashed=crashed.copy()
    crashed.sort()
    s="".join(crashed)
    global combinations
    if s in combinations:
        return True
    else:
        combinations.append(s)
        return False

best_crash={"p_len":inf,"cost":inf}
best_crash_list=[]

def crash_it_dfs(sorted_paths,crashable_dict,crashable_list,crashed,cost):
    # print(crashed)

    curr_max_p_len=max([l[1] for l in sorted_paths])
    # print(curr_max_p_len)

    crit_paths=[]
    for path,p_len in sorted_paths:
        if p_len==curr_max_p_len:
            crit_paths.append(path)
    # print(crit_paths)

    # print(set(crashable_list))
    

    ender=False

    global total_unit_times_crashable
    if len(crashed)==total_unit_times_crashable:
        ender=True


    if not ender:
        # Finds what is activity potentially crashable next
        # bad union,
        # dont need a crashable to crash all crit paths, just crashing one crit is good engouh
        crit_crashable=crashable_list
        for crit_p in crit_paths:
            # old
            # singlecritpcrashable=union(crit_crashable,crit_p) 
            singlecritpcrashable=union(crashable_list,crit_p)
            if len(singlecritpcrashable)!=0:
                crit_crashable=list(set(crit_crashable+singlecritpcrashable))
            else:
                ender=True
        # print(crit_crashable)
        # print(crit_paths,crashable_list)

    # ERROR
    # checks that unique crashed activity limit has not been reached
    if not ender:
        global total_unique_activities_crashable
        unique_crashed_l=list(set(crashed))
        if len(unique_crashed_l)==total_unique_activities_crashable:
            # has certain reached max amount of unique crahsed activities
            # all potential acts to be crashed must have already been crashed

            temp_crit_crashable=crit_crashable.copy()
            for nact in temp_crit_crashable:
                if nact not in unique_crashed_l:
                    # is a new unique, must remove all occurences
                    while nact in crit_crashable:
                        crit_crashable.remove(nact)
            del temp_crit_crashable
        
        if len(crit_crashable)==0:
            # if no more options
            ender=True




    if not ender:
        for crashable in set(crit_crashable):
            ender = False
            
            # print(crashable)
            crashable_list_new=crashable_list.copy()
            crashable_list_new.remove(crashable)
            crashed_new=crashed.copy()
            crashed_new.append(crashable)
            if path_traveled__check(crashed_new)==False:
                cost_new=cost+crashable_dict[crashable]["cost_per"]
                # print("\t",crashed)
                # print(crashable_list_new,crashed_new)
                # print()
                global budget
                if cost_new <= budget:
                    crash_it_dfs(crash_a_route(sorted_paths,crashable),
                                 crashable_dict,
                                 crashable_list_new,
                                 crashed_new,
                                 cost_new)
                else:
                    ender=True
                    break
                
    if ender:
        global debug
        if debug:
            print("ENDER")
            print(crashed,curr_max_p_len,cost,sep=", ")

            print(crashable_list,crit_paths)
            print()
        else:
            global best_crash, best_crash_list
            # {"path":[],"p_len":9999,"cost":999999}
            curr_d={"c_paths":crit_paths,"p_len":curr_max_p_len,"cost":cost,"crashed":crashed}

            if best_crash["p_len"]==curr_max_p_len:
                if best_crash["cost"]==cost:
                    best_crash_list.append(curr_d)
                if best_crash["cost"]>cost:
                    best_crash["cost"]=cost
                    best_crash_list=[curr_d]
                    
            if best_crash["p_len"]>curr_max_p_len:
                best_crash["p_len"]=curr_max_p_len
                best_crash["cost"]=cost
                best_crash_list=[curr_d] 
    

def crash(sorted_paths):
    global crashables
    # id,qty,cost per

    # is a commer seperated list
    crashable_list_csv=crashables.split("\n")
    cleanse(crashable_list_csv)

    
    crashable_list=[]
    crashable_dict={}
    
    if "*" not in crashables:
        for csl in crashable_list_csv:
            id,qty,cost_per=csl.split(",")
            subd={}
            subd["qty"]=int(qty)
            subd["cost_per"]=float(cost_per)
            crashable_dict[id]=subd
            for _ in range(subd["qty"]):
                crashable_list.append(id)
        
        full_possible=[]
        for id in crashable_dict:
            for _ in range(crashable_dict[id]["qty"]):
                full_possible.append(id)

    else:
        print("\n!Notice: wildcard * used, all other crashables will be ignored")
        global activity_list
        full_possible=[]
        for l in crashable_list_csv:
            if "*" in l:
                id,qty,cost_per=l.split(",")
                for act in activity_list:
                    subd={}
                    subd["qty"]=int(qty)
                    subd["cost_per"]=float(cost_per)
                    crashable_dict[act]=subd

                    for _ in range(int(qty)):
                        full_possible.append(act)
                        crashable_list.append(act)
                break
                        

    global debug
    if debug:
        print("crashing information")

        print(crashable_list)


        print(crashable_dict)
    

    crash_it_dfs(sorted_paths,crashable_dict,crashable_list,[],0)
    

def pprint_list(l):
    
    print("[", r", ".join(l),"]")


def count_acts(l:list):
    acts=sorted(list(set(l)))
    countstr=""
    for act in acts:
        count=l.count(act)
        countstr+=(str(act)+"-"+str(count)+";  ")
    return countstr

def print_enders():
    global best_crash,budget,best_crash_list
    print()
    print("Budget: ",budget)
    print("Max reducible to: ", best_crash["p_len"], ", at cost: ",best_crash["cost"])
    
    for ci,critpd in enumerate(best_crash_list):
        print("Combination ",ci+1)
        print("\tCrashed activities: ")
        print("\t\t",end="")
        crashed_acts=sorted(critpd["crashed"])
        pprint_list(crashed_acts)
        print("\t\t",count_acts(crashed_acts))
        
        print("\tNew critical paths: ")
        for l in critpd["c_paths"]:
            print("\t\t->",end="")
            pprint_list(l)
########################################################


def main(input=None):
    if input:
        global MAININPUT
        MAININPUT=input
    activities=get_activities()
   # print(activities)
    bp,bl,sorted_paths=dfs_start(activities)
    crash(sorted_paths)

    if not debug:
        print_enders()
    
main()

    
    

# https://null-tree.github.io/
# report errors to: 3rdelme@gmail.com
# report with input used
