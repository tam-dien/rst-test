.. file-id: 9341
.. generated: 2025-11-06T03:45:02.654794Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. figure:: /images/fig_50.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_39.png
    :align: center
    :width: 50%

    Sample caption.
.. figure:: /images/fig_42.png
    :align: left
    :width: 120px

    Demo figure.
.. code-block:: yaml

    key: value
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_30.png
    :align: right
    :width: 240px

    Demo figure.

.. separator: 9

.. code-block:: bash

    echo hello

.. separator: 6

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_94.png
    :align: center
    :width: 50%

    Test only.

.. separator: 2

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. figure:: /images/fig_29.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 120px
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/fig_21.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.

.. separator: 1

.. code-block:: text

    console.log("hello")
.. code-block:: python

    print('hello')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 8

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 480px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 4

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. bad123::
    option1: value
   bad_indent_option: oops

