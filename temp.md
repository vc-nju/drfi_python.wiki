```python
`annFile='{}/annotations/instances_{}.json'.format(dataDir,dataType)
coco=COCO(annFile)
catIds = coco.getCatIds(catNms=['person','dog','skateboard']);

def coco2pic(img, ann, k):
    plt.figure()
    plt.imshow(np.zeros_like(img, dtype=np.int8))
    c = 1
    polygons = []
    colors = []
    for i in range(len(ann)):
        if ann[i]["iscrowd"] == 1:
            print("got RLE")
            return
    segs = [ann[i]['segmentation'][0] for i in range(len(ann))]
    for seg in segs:
        poly = np.array(seg).reshape(int(len(seg)/2), 2)
        polygons.append(Polygon(poly))
        color = (np.ones((1, 3)) * c).tolist()[0]
        colors.append(color)
        c += 3
    ax = plt.gca()
    ax.set_autoscale_on(False)
    try:
        p = PatchCollection(polygons, facecolor=colors, linewidths=0, alpha=1)
        ax.add_collection(p)
        path = './val_coco2pic/' + str(k) + '.png'
        plt.savefig(path)
    except ValueError:
        pass


def get_anns():
    #path = './val_coco2pic/1.png'
    k = 0
    for i in range(1000):
        number = np.random.randint(139,581782)
        imgIds = coco.getImgIds(imgIds = [number])
        try:
    	    img = coco.loadImgs(imgIds[np.random.randint(0,len(imgIds))])[0]
        except KeyError:
            print("attention")
            continue
        I = io.imread(img['coco_url'])
        #print(type(I))
        annIds = coco.getAnnIds(imgIds=img['id'], iscrowd=0)
        anns = coco.loadAnns(annIds)
        t = anns[0]['segmentation']
        import pickle
        with open("data", "wb+") as file:
             pickle.dump([I, t] ,file)
        # cv2.fillConvexPoly(I, t, (255, 255, 255))
        _path = './val_origin/' + str(k) + '.jpg'
        cv2.imwrite(_path, I)
        #print(anns)
        #path = './val_coco2pic/' + str(i) + '.png'
        #coco2pic(I,anns,path)
        coco2pic(I,anns,k)
        k += 1
        if k>=50:
            break
        # coco.showAnns(anns)

if __name__ == '__main__':
    get_anns()
`
```