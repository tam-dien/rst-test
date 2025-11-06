.. file-id: 13799
.. generated: 2025-11-06T03:45:03.459170Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_85.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 10

.. code-block:: yaml

    key: value

.. separator: 10

.. figure:: /images/fig_32.png
    :align: left
    :width: 50%

    Demo figure.
.. figure:: /images/fig_14.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: yaml

    key: value

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 2

.. code-block:: yaml

    key: value
.. figure:: /images/fig_53.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_70.png
    :align: right
    :width: 480px

    Sample caption.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 8

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.

.. separator: 10

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")

.. separator: 6

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. note::

    Curabitur sodales ligula in libero.
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
