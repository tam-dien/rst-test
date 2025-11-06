.. file-id: 13090
.. generated: 2025-11-06T03:45:03.330337Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_75.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_31.png
    :align: center
    :width: 240px

    Sample caption.

.. separator: 9

.. figure:: /images/fig_64.png
    :align: right
    :width: 120px

    Test only.
.. figure:: /images/fig_28.png
    :align: center
    :width: 480px

    Sample caption.

.. separator: 6

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello

.. separator: 1

.. code-block:: python

    print('hello')

.. separator: 9

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 10

.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_85.png
    :align: left
    :width: 240px

    Demo figure.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_93.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. figure:: /images/fig_84.png
    :align: left
    :width: 120px

    Demo figure.
.. code-block:: python

    print('hello')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
