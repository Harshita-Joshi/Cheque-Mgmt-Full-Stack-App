FROM alpine
COPY ./generate_mock.sh .
RUN chmod +x generate_mock.sh
RUN apk --no-cache add curl bash
ENTRYPOINT ["./generate_mock.sh"] 
