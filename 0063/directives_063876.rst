.. file-id: 63876
.. generated: 2025-11-06T03:45:13.251012Z

Directive Stress Suite
======================

.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 480px
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 75%
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 5

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 50%
.. code-block:: yaml

    key: value

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. figure:: /images/fig_42.png
    :align: left
    :width: 75%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/fig_39.png
    :align: right
    :width: 120px

    Caption with *emphasis*.

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_27.png
    :align: right
    :width: 120px

    Test only.

.. separator: 1

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: text

    console.log("hello")
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_59.png
    :align: left
    :width: 240px

    Performance case.
.. figure:: /images/fig_47.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: yaml

    key: value
.. code-block:: python

    print('hello')

.. separator: 2

.. code-block:: text

    console.log("hello")

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
